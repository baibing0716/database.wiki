# 一、主从复制
## 1.1 主从复制概述
```
主从复制：指master的DDL和DML操作通过binLog传到slave服务器中，然后在从库上对这些binLog重新执行（重做），从而保证了master和slave的数据一致

Mysql的主从复制特点：
       
         Mysql支持一台master向多台slave进行从库的复制，slave也可以作为其它从服务器的master,实现链状复制；（可扩散的复制）

Mysql主从复制解决的问题:

         1. 主库出现问题，可以快速的切换到从库提供服务
 
         2. 读写分离，降低master的访问压力

         3. 可以在从库进行备份，避免备份期间影响主库的服务
```
## 1.2 主从复制的原理
```
1. 主库的更新SQL(update、insert、delete)被写到binlog

2. slave主动发起连接，连接到主库。

3. 此时master创建一个线程binlog dump thread把binlog的内容发送到slave

4. slave启动之后，创建一个IO线程，读取master发送过来的binlog内容，读取内容放到slave机器的relay log

5. 从库创建一个SQL线程，从relay log中读取内容，从ExecMasterLog_Pos位置开始执行读取更新事件，将更新内容写入到slavedb中
```
![主从复制原理图](https://img-blog.csdnimg.cn/img_convert/76b42ef2fbbb2486d09c3b854aeb9f35.png)
# 二、分库分表
# 三、读写分离