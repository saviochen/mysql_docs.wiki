## 1 原理
innodb的二级索引与cluster index相同，也存储在B+树中。cluster index与二级索引的B+树节点散落在数据文件中。在此如架构下，一条普通的DML都可能因为需要修改多个二级索引，而带来大量随机IO，对innodb的性能带来巨大挑战。

change buffer就是为了解决二级索引随机IO问题而引入的缓存。当待插入、删除、修改的记录所在的二级索引页面不在buffer pool中时，修改内容会以记录的形式缓存到change buffer中。当二级索引页面最终被读入buffer pool中时，需要检查change buffer中是否有该页面的修改记录，如果存在需要将修改记录则将其合并到新读入的二级索引页面上再返回。change buffer适用于buffer pool大小有限，无法将所有数据缓存到buffer pool，并且有大量二级索引需要更新的场景。但如果buffer pool足够大到能缓存所有索引页面，或者随机IO的速度和顺序IO的速度所差无几，也可以考虑关闭change buffer。

## 2 实现
innodb在Mysql-5.5版本之前的版本中只支持了二级索引的insert buffer，后续才支持了update和delete，名称改为了change buffer。而在代码层面上，很多以ibuf为前缀的参数、函数、文件沿袭了下来，没有做修改。

change buffer本身也是一颗B+树，它位于系统表空间（space_id为0），根结点的page_no固定为4（FSP_IBUF_TREE_ROOT_PAGE_NO），所有innodb用户表的二级索引变更都缓存在同一颗B+树上。一条change buffer record中的信息包括：

* IBUF_REC_FIELD_SPACE：二级索引的space_id。
* IBUF_REC_FIELD_MARKER：用于以4.1.x版本为界区分新旧版本，新版本该值为0。
* IBUF_REC_FIELD_PAGE：二级索引的 page_no。
* IBUF_REC_FIELD_METADATA分为以下三项信息：
  * IBUF_REC_OFFSET_COUNTER：相同space_id和page_no页面内的操作序号，单调递增。
  * IBUF_REC_OFFSET_TYPE：缓存的操作的类型，IBUF_OP_INSERT（插入）； IBUF_OP_DELETE_MARK （用户删除，二级索引的删除都是delete_mark + insert）； 
  * IBUF_OP_DELETE（purge操作）。
  * IBUF_REC_OFFSET_FLAGS：待操作的用户记录格式，REDUNDANT / COMPACT。
* IBUF_REC_FIELD_USER：用户列数据。

change buffer的B+树以（space_id、page_no、counter）为主键，来确保记录的唯一性以及apply时的顺序。change buffer在正常运行过程中必须保证缓存合并到二级索引后，二级索引不能发生分裂或合并操作，否则缓存到主键将对应到未知的页面而失效。page_size是默认大小16KB。为实时获取目标二级索引页面的剩余空间，innodb的方案是在数据文件中（ibdata或ibd）。page_no为1、1+16384*N的页面都是FIL_PAGE_IBUF_BITMAP类型，用于记录其后16384个页面change buffer的信息。FIL_PAGE_IBUF_BITMAP页面用4个bit来描述一个页面：
* IBUF_BITMAP_FREE占2个bit，表示页面空闲的空间范围。其值是页面当前剩余空间max_ins_size/512字节的结果。0表示max_ins_size处于[0,512)字节中间，1表示max_ins_size处于[512,1024)字节中间，2表示max_ins_size处于[1024,2048)字节中间，3表示max_ins_size大于2048字节（ibuf_index_page_calc_free_bits）。
* IBUF_BITMAP_BUFFERED占1个bit：表示页面是否有操作缓存，准备向change buffer B+tree插入前会将对应二级索引页面的IBUF_BITMAP_BUFFERED设置为true（ibuf_insert_low）。二级索引页面物理页面被读入buffer pool时会根据该标记判断是否需要进行change buffer 合并操作（buf_page_io_complete）。
* IBUF_BITMAP_IBUF占1个bit：表示页面是否为change buffer B+tree 的节点。

DML运行过程中会实时将二级索引信息变化更新到FIL_PAGE_IBUF_BITMAP页面中。在change buffer插入过程中，如果发现准备插入的change buffer record可能会导致二级索引页面分裂，则插入失败并调用ibuf_get_merge_page_nos触发一次从当前cursor位置附近开始的异步的change buffer 合并操作，目的是尽量将当前页面的缓存操作做一次合并（ibuf_insert_low）。此外为避免出现空页面，需要在purge线程真正删除记录时使用ibuf_get_volume_buffered预估合并完页面所有change buffer record之后的记录数，如果二级索引页面上记录等于1（加上purge线程这次缓存的删除操作将变为空页面），则索引插入失败，改走正常读入物理页面逻辑。

二级索引记录没有trx_id这一系统列，这为缓存purge线程删除记录操作带来了困难，难以区分真正要删除掉的记录。为避免purge线程删除操作误删用户reinsert的二级索引记录，如果purge操作先进入ibuf_insert，则用户后续的insert操作将放弃缓存插入，转而读取物理页面；如果insert操作先进入ibuf_insert，则purge操作也放弃缓存删除。

change buffer页面的与普通索引页面相同，其修改也是先记录redo日志后刷盘，在crash recovery时，同样需要redo来保证一致性。change buffer可以理解为记录在index page上的二级索引更改日志。

## 3 缓存条件
只有满足一定条件时，二级索引变更才会被change buffer缓存，判断条件如下（ibuf_should_try）：
* 用户设置了innodb_change_buffering，innodb_change_buffer_max_size非0。
* 非数据字典表空间，非聚簇索引，非空间索引。
* 对IBUF_OP_INSERT操作要求二级索引为非unique类型，对于其他操作不限制二级索引是否为unique类型。
* 只缓存二级索引叶子结点（不包括B+树只有一层时的根节点）。
* 表上没有flush 操作，例如执行flush table for export时，不允许对表进行缓存 （通过dict_table_t::quiesce进行标识）。
* 二级索引不能只包含降序列。

## 4 合并时机
有以下几种场景会触发change buffer合并操作：

* 用户线程触发二级索引页面的读取时，例如用户通过二级索引查询数据（buf_page_io_complete）。
* 尝试将缓存插入change buffer，但预估二级索引页面空间不足，可能导致页面分裂时，会调用ibuf_get_merge_page_nos从当前cursor位置附近开始的异步的change buffer merge（ibuf_insert_low）。
* change buffer B+tree size空间变化（ibuf_contract_after_insert）：
  * size小于innodb_change_buffer_max_size配置大小时，不做处理。innodb_change_buffer_max_size默认为25%，表示change buffer占BP的25%。
  * size介于innodb_change_buffer_max_size配置大小与innodb_change_buffer_max_size配置大小 + 5之间，执行一次异步change buffer merge，位置随机。
  * size大于innodb_change_buffer_max_size配置大小 + 5 （IBUF_CONTRACT_ON_INSERT_SYNC）时，执行一次同步change buffer merge（ibuf_contract），位置随机。
  * size大于innodb_change_buffer_max_size配置大小 + 10（IBUF_CONTRACT_DO_NOT_INSERT）时，执行一次同步change buffer merge（ibuf_contract），不再允许change buffer插入。
* innodb master线程调用ibuf_merge_in_background 合并change buffer。master线程较为空闲时，会以100%的io capacity合并change buffer（srv_master_do_idle_tasks），系统活跃时则根据change buffer size来控制io capacity，size越大io capacity比例越高（srv_master_do_active_tasks）。
* slow shutdown时，会调用ibuf_merge_in_background全量合并change buffer（srv_master_do_shutdown_tasks）。
* 对某个表执行flush table for export操作时，会调用ibuf_merge_space强制合并change buffer（row_quiesce_table_start）。合并change buffer是为flush for export准备的，避免准备拷贝的ibd文件对change buffer有依赖。

## 5 总结
本文从原理、实现、缓存时机、合并时机等方面介绍了InnoDB Change Buffer优化。