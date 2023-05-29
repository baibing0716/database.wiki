# 一、Mysql的日志分类
```
日志文件存在的意义： 记录DBMS在运行期间发生的变化; 

(1) 错误日志

(2) 查询日志

(3) 慢查询日志

(4) 事务日志

(5) 二进制日志

(6) 中继日志
```
## 1.1 hostname.err（错误日志）
```
错误日志：hostname.err  其中hostname为服务器主机名             路径：在DB的数据文件的目录中       默认：开启（且无法被禁用）

日志文件配置（日志存储位置、日志级别）：

log_error = on|文件路径                       # 是否启用错误日志,on表示开启,文件路径表示指定自定义日志路径

log_warnings = 1|0                           # 是否记录warnings信息到错误日志中

日志文件作用：
（1）service start和close过程中的信息;        # 不一定是错误信息，比如mysql是如何去初始化存储引擎的过程记录在错误日志里等等

（2）service 在运行期间错误信息;              # 比如sock文件找不到，无法加载mysql数据库的数据文件，如果忘记初始化mysql或data dir路径找不到，或权限不正确等 都会记录在此

（3）事件调度器运行一个事件产生的信息;         # 一旦mysql调度启动一个计划任务的时候，它也会将相关信息记录在错误日志中

 (4) 在slave服务器上启动DBMS进程产生的信息；  # 主从复制环境下，服务器进程信息也会记录在错误日志中
```
## 1.2 general log(通用日志)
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