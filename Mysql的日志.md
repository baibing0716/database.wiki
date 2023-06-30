# 一、Mysql的日志分类
```
日志文件存在的意义： 记录DBMS在运行期间发生的变化; 

数据库的存放数据：data file        有缓冲         名称 data buffer

数据库的存放日志：log file         有缓冲         名称 redo log buffer

(1) 错误日志

(2) 查询日志

(3) 慢查询日志

(4) 事务日志

(5) 二进制日志

(6) 中继日志
```
## 1.1 hostname.err（错误日志）
```
错误日志：hostname.err  其中hostname为服务器主机名             路径：在DB的数据文件的目录中 /var/log目录下mysqld.log       默认：开启（且无法被禁用）

日志文件配置（日志存储位置、日志级别）：show variables like '%log_error%';

log_error = on|文件路径                       # 是否启用错误日志,on表示开启,文件路径表示指定自定义日志路径

log_warnings = 1|0                           # 是否记录warnings信息到错误日志中

日志文件作用：
（1）service start和close过程中的信息;        # 不一定是错误信息，比如mysql是如何去初始化存储引擎的过程记录在错误日志里等等

（2）service 在运行期间错误信息;              # 比如sock文件找不到，无法加载mysql数据库的数据文件，如果忘记初始化mysql或data dir路径找不到，或权限不正确等 都会记录在此

（3）事件调度器运行一个事件产生的信息;         # 一旦mysql调度启动一个计划任务的时候，它也会将相关信息记录在错误日志中

 (4) 在slave服务器上启动DBMS进程产生的信息；  # 主从复制环境下，服务器进程信息也会记录在错误日志中
```
## 1.2 general log(查询日志)
```
查询日志：就是Mysql中的通用日志              # 记录数据库执行的所有命令，不论语句的正确与否都会被记录  

查询日志作用： 高并发下开启后分析【哪些语句执行比较密集】，执行密集的数据是否能够作为缓冲，帮助分析问题;

查询日志的配置：

show variables like "%general_log%;   

general_log               off                                               # 是否开启查询日志

general_log_file          /var/lib/mysql/DB-Server.log                      # 查询日志的存储位置

查询日志的输出方式：（以怎样的形式保存） 
show variables like "log_output"

log_output FILE


log_output取值有如下的4种
(1) file          将日志存储在file中

(2) table         将日志存储Mysql数据库的general_log表中

(3) file,table    将日志同时存储在file和general_log表中，改值会徒增很多IO压力，一般不会这样修改

(4) none          不记录日志，即使general_log设置为on, 如果log_output设置为null, 也不记录查询日志

## log_output参数影响 general_log 和 慢查询日志的输出
```
### 1.2.1 开启、关闭查询日志
```
// 方式一： 通过cmd设置（推荐）
set global  general_log = 1
set global  log_output = 'table'

// 方式二： 通过conf设置my.ini配置
gerneral-log = 1                         # 是否开启查询日志

log_output='table'                       # 查询日志保存类型
```
### 1.2.2 查看查询日志信息、修改查询日志名称、存储位置
```
select * from mysql.general_log;         # 查看Mysql数据库中的查询日志

show variables like 'general_log%';      # 查看查询日志的名称、存储位置

set global general_log = 'OFF';          # 关闭查询日志

set global general_log_file = '/workspace/baibing/mysql_generalLog.log'; # 设置日志的输出路径
```
## 1.3 slowQueryLog(慢查询日志)
### 1.3.1 slowQueryLog日志的介绍
```
作用：主要用来记录Mysql中【超过指定时间的SQL语句】;                       # 查看哪些语句的执行效率比较低，为了进行优化（默认关闭）

查看慢日志的参数：
show variables like "%log_slow%";

可以通过设置变量的值，也可以将其在配置文件中配置
---------------------------------------
slow_query_log：                 # 是否启用慢查询日志，默认为0;     可设置为0、1; 1表示开启。

slow_query_log_file：            # 指定慢查询日志位置及名称，默认值为host_name-slow.log，可指定绝对路径。

long_query_time：                # 慢查询执行时间阈值，超过此时间会记录，默认为10，单位为s。

log_output：                     # 慢查询日志输出目标，默认为file，即输出到文件。

log_timestamps：                 # 主要是控制 error log、slow log、genera log 日志文件中的显示时区，默认使用UTC时区，建议改为 SYSTEM 系统时区。

log_queries_not_using_indexes：  # 是否记录所有未使用索引的查询语句，默认为off。

min_examined_row_limit：         # 对于查询扫描行数小于此参数的SQL，将不会记录到慢查询日志中，默认为0。

log_slow_admin_statements：      # 慢速管理语句是否写入慢日志中，管理语句包含 alter table、create index 等，默认为 off 即不写入。


## 通常情况下，slowQueryLog中只需要设定阈值时间即可，其余的参数可按默认配置;
slow_query_log = 1  首先开启慢查询日志

long_query_time = 2 设定查询时间 超过2s的被认定为慢查询日志，其中long_query_time的精度可以精确到us（微秒） 如long_query_time  = 0.000002;

## 默认情况下，slowQueryLog不会记录管理语句，也不会记录不使用索引进行查找的查询语句
---------------------------------------------------------------------------------------------
监控所有慢查询语句的时候，应该设定如下的参数：
log_slow_admin_statements = 1                  # 记录比较慢的管理语句

log_queries_not_using_index = 1                # 记录执行比较慢的未使用索引的语句
---------------------------------------------------------------------------------------------
```
### 1.3.2 slowQueryLog的分析工具
```

pt-query-digest工具： 是分析Mysql的查询日志的工具; 可以分析binLog、GeneralLog、SlowQueryLog

可以通过show processlist或tcpdump抓取Mysql协议的数据来分析

// 直接分析慢查询日志
pt-query-digest slow.log > slow_report.log 

# 该工具的功能：
将查询的剖析报告打印出来，可以分析结果输出到文件中，分析过程是先对查询语句的条件进行参数化，然后对参数化以后的查询进行分组统计，统计出各查询的执行时间，次数，占比等
```

## 1.4 事务日志----详见数据库的事务---在刷脏页之前就已经刷到磁盘上了----最大限度保证数据不会丢失
```
(1) redo Log：重做

(2) undo Log: 回滚

协作的日志：bin Log
```
## 1.5 binLog(二进制日志)----记录所有DDL语句、DML语句，但不包括查询语句(Select、Show)
# 1.5.1 binLog前言
```
binLog：是一个二进制文件; 记录了数据库表的变更(create、alter table...)、数据表的变更(Insert、Update、Delete...)的所有操作

binLog作用：

（1）恢复数据

（2）主从复制

（3）审计：是否有SQL注入问题

（4）存储引擎的崩溃恢复； （事务在存储引擎内部的状态：prepared 和 commit 两种）

事务的状态为prepared: 是提交还是进行回滚，参考binLog, 若事务仍在binLog中，将其提交; 若不在binLog中，将其回滚
```
### 1.5.2 binLog的开启关闭
```
（1）binLog 默认关闭

（2）开启配置my.ini配置文件即可

log-bin = [base-name]                                 # 启动二进制日志

若不指定base-name，则binLog的文件名为主机名，并以自增数字作为后缀, 如mysql-bin.000001，所在目录为数据库所在目录（datadir）

文件后缀名自增的条件：
（a）文件大小达到max_binlog_size参数设置值时。
（b）执行flush logs命令。
（c）重启mysqld进程。
```
### 1.5.3 binLog的保存的数据格式
```
show variables like '%binlog_format%';
---------------------------------------
(1) statement模式：只记录执行的SQL，不需要记录每一行数据的变化; 
   
                  优点： 减少binLog的日志量，避免大量IO操作，提升系统性能
                  缺点： 若SQL中包含了函数可能出现数据不一致的情况；如uuid函数，主从复制同步到slave后，执行结果不一致

(2) row模式：不记录SQL上下文相关信息，只记录某一条记录被修改成的什么样子
                  
                  优点：清楚详细的记录每一行的数据修改细节
                  缺点：日志量太大，导致IO性能降低

(3) mixed模式： 系统自动判断是用statement模式还是row模式;  一般情况下采用statement模式保存binLog，主从复制采用的row模式保存binLog
```
### 1.5.4 binLog的参数
```
show variables '%log_bin%';
----------------------
max_binlog_size:  单个binLog文件大小（默认1G）        特殊情况：binlog文件可能会大于max_binlog_size参数设定的阈值; 由于一个事务所产生的事件必须记录在同一个

binLogfile中，所以即使binlog文件的大小达到max_binlog_size参数指定的大小，也要等到当前事务的所有事件全部写入到binlog文件中才能切换，这样就会出现特殊情况;

binlog_cache_size: 未提交事务的binLog是被记录到缓冲中，事物提交时将缓冲写入binLog，缓冲区的大小由binlog_cache_size决定; (默认大小32K)

                   binlog_cache_size是基于session的，当开启一个事务时会自动分配一个binlog_cache_size;

                   SHOW GLOBAL STATUS;             # 查看binlog_cache_use【使用缓冲写二进制日志的次数】、binlog_cache_disk_use【使用临时文件写二进制日志的次数】
sync_binlog:  参数sync_binlog=[N]中的N表示每提交多少个事务就进行binlog刷新到磁盘。如果将N设为1，即sync_binlog=1表示采用同步写磁盘的方式来写二进制日志，每次事务提交时就会刷新binlog到磁盘；
              sync_binlog为0表示刷新binlog时间点由操作系统自身来决定，操作系统自身会每隔一段时间就会刷新缓存数据到磁盘；              

binlog-do-db&binlog-ignore-db: 需要写入、忽略写入哪些库的二进制日志；默认为NULL，即需要同步所有库的日志到二进制日志

log-slave-update：如果发生了主从复制，且是slave机器必须设置该值为on

binlog-format: binLog保存的数据格式

log_bin_trust_function_creators： 默认off 参数开启会限制存储过程、Function、触发器的创建
```
## 1.5.5 查看、清理binLog
```
(1) 用二进制的查询工具 mysqlbinlog

    mysqlbinlog 参数选项 二进制日志

              -d     指定数据库名称，只列出与该db有关的操作
              -o     忽略日志中的前n行的cmd
              -v     将行事件（数据变更为）重构为SQL操作
              -w     将行事件（数据变更为）重构为SQL操作，输出注释信息
(2) 清理binlog的方式

     （a）主动清理方式

          reset master                               删除全部的binlog, 日志编号从binlog.000001重新开始
         
          purge master logs to 'binlog.数字'         删除指定数字之前的所有binlog

          purge master logs before 'yyyy-mm-dd hh24:mi:ss'  删除指定时间之前的所有binlog

     （b）定时被动清理方式

         Show variables like '%binlog_expire_logs_seconds%';                # 可以设置该参数 默认30天，超过30天的会被自动清理
```
## 1.6 slave服务器上的(relayLog)
### 1.6.1 relayLog的原理
```
# slave服务器上的relayLog上的中继日志; 从服务器读取中继日志，并根据中继日志的内容对从服务器的数据进行更新，完成主从服务器的 数据同步;

文件的格式：从服务器名 -relay-bin.序号

索引文件： 从服务器名 -relaybin.index

master-----数据发生了改变----写binLog---------slaveIO线程读取masterBinlog----write-------slaveRelayLog----slave的SQL线程根据relayLog同步数据

主从复制的关键：保证master的binLog和slave的relayLog内容一致，实现数据的同步
```
### 1.6.2 relayLog的参数
```
max_relay_log_size: relaylog文件的最大值;      默认0，表示和binlog文件大小一致;  (单位byte)

relay_log： 设置relayLog文件的路径和名称;

relay_log_basename: relaylog日志文件的基础名称，就是去掉文件后缀之后的文件名称

relay_log_index：relaylog日志的索引文件，里面记录了所有当前有效的relaylog日志文件列表。
                 可以指定这个索引文件的名称和存储目录，不过我们一般配置它和relaylog在同一目录下。

relay_log_info_file：这个文件里面，记录当前正在使用到的relaylog的文件名称和日志文件中的位置偏移量，以及master节点上面的binlog日志偏移量。
                     这个文件的名称为relay-log.info，它的目录和relaylog在同级目录下。

relay_log_info_repository：这个参数标识着上面的relay_log_info_file中的信息是记录在磁盘目录上，还是记录在表中。它有两个取值范围，分别是FILE或者TABLE。
```