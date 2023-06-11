## 1 原理
innodb的数据存储于B+树中，B+树通常不会太高，通常只有3到5层。在大量并发查询的场景中，即使所有路径上的页面都在内存中，从根节点到叶节点的寻路涉及到多层页面内记录的比较，此过程消耗的CPU可能称为瓶颈。

对寻路的CPU开销优化分两部分，第一部分为尽可能避免寻路次数，innodb为此设计了多个优化，例如一次寻路多缓存几条记录到fetch_cache中；寻路结束将cursor缓存到row_prebuilt_t::pcur，方便下次查询复用。第二部分为尽可能避免单次寻路的开销。Adaptive hash index（AHI）便是为此而设计。AHI可以理解为建立在B+树上的索引，它采用自适应的方式管理，为B+树寻路建立以查询条件为key，B+树record地址为value的hash index。

AHI的大小为buffer pool size的1/64，在buf_pool_init中调用btr_search_sys_create初始化。为了避免AHI的锁竞争压力，innodb支持AHI分区，可以使用innodb_adaptive_hash_index_parts参数配置分区个数，默认为8。当buffer pool size动态调整大小为原大小的2倍以上或者1/2以下时，AHI也随之调用btr_search_sys_resize调整大小（buf_pool_resize）。

## 2 创建过程
当innodb_adaptive_hash_index参数打开，非临时表、非空间类型的索引会累加索引被使用的次数，当使用次数小于17（BTR_SEARCH_HASH_ANALYSIS），当前索引被认为不够热，被自动忽略（btr_search_info_update）。索引次数达标后，进入下一步骤。

AHI的key与用户的查询条件相关，每个索引（dict_index_t）都包含用于存储查询条件的search_info（btr_search_t）。search_info主要用三项信息描述查询条件：完整匹配的匹配列数n_fields，不完整匹配的列的前缀字节数n_bytes，是否为左侧匹配left_side。如果查询条件与上一次缓存的相同，则将search_info->n_hash_potential加1。否则清空search_info，重新设定index的查询条件（btr_search_info_update_hash）。

即使索引通过了筛选，查询条件通过了考核，AHI也不会对索引的每个页面都建立hash index。对于需要创建AHI的页面还需要经过一轮筛选：某页如果能通过当前search_info命中，则对页面的n_hash_helps加1（当前search_info首次命中到页面，还会将search_info信息记录在页面buf_block_t中）。如果页面的n_hash_helps大于记录数/16（BTR_SEARCH_PAGE_BUILD_LIMIT）并且search_info->n_hash_potential大于100（BTR_SEARCH_BUILD_LIMIT），则对该页面创建AHI。对于已经创建过AHI的页面，只有页面的n_hash_helps大于记录数的两倍，或者search_info发生改变了才会重新创建AHI（btr_search_update_block_hash_info）。

创建AHI之前，会先检查AHI锁的状态，如果其他线程正在持有AHI的X锁，则先跳过本次AHI的创建。原因是当前处于B+树搜索的关键路径，在此处等锁会拖累其他B+树的搜索效率，而本次search_info→n_hash_potential和页面的n_hash_helps状态并未清空，下一次该页面被读取时会再次触发AHI创建流程。AHI的创建过程分为5步（btr_search_build_page_hash_index）：

1. 再次判断innodb_adaptive_hash_index参数打开，并且当前索引非临时表索引。
2. 加AHI的S锁，如果当前页面已经创建AHI并且与当前search_info不同，则解锁后调用btr_search_drop_page_hash_index删除旧AHI索引，否则直接解开S锁。
3. 根据当前search_info挑选出具有代表性的记录，计算hash fold值，并记录在folds和recs两个数组中。举例，假设page上记录为 (2,1), (2,2), (5, 3), (5, 4), (7, 5), (8, 6)，n_fields＝1。
  * 若left_most为true，则hash存储的记录为(2,1) , (5, 3), (7, 5), (8,6)。
  * 若left_most为false，则hash存储的记录为(2, 2), (5, 4), (7,5), (8, 6)。
4. 重新加上AHI的X锁，检查block上的search_info，如果发生变化则放弃本次AHI构建，否则插入上一步准备好的folds和recs两个数组，插入AHI中。
5. 解开AHI的X锁，释放folds和recs两个数组的内存。

## 3 使用条件
AHI的使用在B+树搜索的关键路径上，使用AHI的几个条件如下（btr_cur_search_to_nth_level）：
1. AHI处于非X锁状态。AHI查询过程中要加AHI的S锁，等锁会导致AHI得不偿失。
2. 加锁模式为BTR_SEARCH_LEAF或BTR_MODIFY_LEAF，即本次查询不变更B+树结构，只在叶子节点查询或者修改页面内的单条记录。
3. 索引上的search_info显示上一次AHI使用成功。
4. 当前索引非空间索引。

满足上述条件后，在正式搜索AHI之前，会再次对比索引的最新search_info是否已经被重置了，即search_info→n_hash_potential是否等于0，以及当前查询条件的列数相比search_info是否完整。前者等于0意味着当前旧AHI记录已经被删除；后者查询条件不足意味着当前查询条件不足以构建AHI的key值进行查询，两种情况都只能放弃AHI查询，转而使用正常的B+树搜索（btr_search_guess_on_hash）。接下来，将查询条件转化为AHI的key值，加AHI的S锁从AHI中读取数据（ha_search_and_get_data）。如果查询失败了，并且页面上的search_info信息仍然与索引上的search_info相同，则会将新的记录插入AHI中（btr_search_update_hash_ref）。

从上述AHI创建过程中可以看到，只有查询模式较为固定的业务才能经过层层筛选，创建出AHI，从该功能中受益。

## 4 自适应维护
1. 自动插入与更新：叶节点的新记录如果未产生页面重组，则新记录插入或更新到AHI中（btr_search_update_hash_on_insert、btr_search_update_hash_node_on_insert）。
2. 自动记录删除：记录删除时，如果记录的fold存在于AHI中，则将其删除（btr_search_update_hash_on_delete）。
3. 自动全页面记录删除：AHI作用是加速内存中B+数的搜索。当页面从内存淘汰（buf_LRU_free_page）时，AHI会自动删除。此外，页面发生合并、分裂时记录地址发生变更，调整后的页面相当于新读入内存的页面，旧AHI信息会删除（btr_search_drop_page_hash_index）。删除方法为找到页面所有具有代表性的folds，调用ha_remove_all_nodes_to_page删除。
4. 自动全索引AHI删除：当索引被删除时则需要所有此索引相关AHI删除。删除方法为遍历LRU list上的所有页面，将该索引的页面存入数组中。最后逐一删除每个页面的AHI记录（btr_drop_ahi_for_index）。
5. 自动全表记录AHI删除：当表被删除时，触发全表记录的AHI删除。删除方法为逐一删除每个索引的AHI记录（btr_drop_ahi_for_table）。不过但表非常大时，全表记录的AHI删除非常缓慢，删表过程持有dict_sys->mutex，将长时间阻塞此实例其他DDL操作，其他DDL操作也会长期持有更多资源，进而阻塞整个系统。一种tradeoff的做法是当改表的AHI记录数量足够多或者比例足够大时将整个AHI都清空。AHI的清空不影响数据查询的正确性，而AHI最终还能再次创建。上述方法可以用此暂时的效率降低换来系统的稳定。

## 5 总结
本文从原理、AHI创建过程、使用条件、自适应维护等方面介绍了InnoDB Adaptive hash index优化。