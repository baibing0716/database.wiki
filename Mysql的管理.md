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
![主从复制原理图](https://s2.51cto.com/images/blog/202107/14/4f6df97f8bb08408e10a42e3e4993a42.png?x-oss-process=image/format,webp/resize,m_fixed,w_1184)

## 1.3 搭建主从复制
```
假定master: 192.168.100.200   slave: 192.168.100.201

大前提：Mysql的两个版本必须一致
---------------------------------------------主库配置-------------------------------------------------
第一步： 开放master Mysql服务的指定端口 默认3306

        (1) 方式一 通过防火墙开启指定的端口号

         firewall-cmd --zone=public --add-port=3306/tcp--permanent              # 添加单个端口

         firewall-cmd -reload                                                   # 重置防火墙配置（改变防火墙配置必须执行此句）

        (2) 方式二 直接关闭防火墙

         systemctl stop firewalld.service                                      # 关闭防火墙
 
         systemctl disable firewalld.service                                   # 设置防火墙不会开机自启

第二步： 修改主库的配置文件/etc/my.cnf

# Mysql服务ID，保证整个Mysql服务集群的唯一性（取值范围 1---2^31, 默认为1）

server-id=1

# 表示当前DBMS是否为只读  1: 只读    0：读写 ,         主库配置可读写，从库为只读；

read-only=0

# 忽略不打算同步的数据库 (可指定多个)

# binlog-ignore-db=mysql                     

# 指定同步的数据库

# binlog-do-db=db01

*********************如果最后两个参数都不配置的话默认会同步所有***************************************

第三步： systemctl restart mysqld              # 修改配置文件必须重启Mysql服务

         systemctl status mysqld               # 查看master的Mysql服务的状态为Active即可

第四步：
         登录master的Mysql，创建从库想要远程连接的账户、密码，并且赋予该账户主从复制的权限

         Create User '用户名'@'%' Identified With  mysql_native_password By 'Root@123456';

         Grant Replication Slave On *.* To '用户名'@'%';

         实际操作中只需要改用户名为自己想要的即可

第五步： 主库此时不能进行任何的增删改的动作
---------------------------------------------从库配置------------------------------------------------- 
第一步： 修改/etc/my.cnf文件

        # Mysql服务ID，保证整个Mysql服务集群的唯一性（取值范围 1---2^31, 默认为1）

        server-id=1

        # 表示当前DBMS是否为只读针对的是普通用户

        read-only=1   

        super-read-only=1                                 # root用户可以进行读写 可以设置也可以不设置 看需要

第二步： systemctl restart mysqld              # 修改配置文件必须重启Mysql服务

         systemctl status mysqld               # 查看slave的Mysql服务的状态为Active即可

第三步： 登录从库mysql终端，进行主从库的关联
            
        在Mysql版本确定之后选择下面的一条语句在从库进行执行：

        Change Replication Source To Source_Host = 'masterIP', Source_User = '用户名', Source_Password = 'Root@123456', Source_Log_File = 'binLog.000001', Source_Log_Pos='数字';                      # 针对高版本

        Change Master To Master_Host = 'masterIP', Master_User = '用户名', Master_Password = 'Root@123456', Master_Log_File = 'binLog.000001', Master_Log_Pos='数字';                                       # 针对8.0.23之前的版本

        Source_Log_File: 表示从那个binLog开始同步
        
        Source_Log_Pos： 从binLog的哪一位置开始同步（文件的偏移量）

        在==主库==中执行Show master status;                       # 查看Source_Log_File和Source_Log_Pos应该填写的值

第四步： 开启主从库之间的同步
        
       start replica;                                       # 针对8.0.22之后版本

       start slave;                                         # 针对8.0.22之前版本

第五步： 查看从库的状态
      
       show replica status\G;                               # \G一列数据 按行显示

       show slave status\G;                                  
*********************如果Replica_IO_Running和Replica_SQL_Running都为yes证明主从复制OK了***************************************
```
## 1.4 主从复制的方式及Mysql的主从复制引入的主从同步时延
```
(1) 异步复制==Mysql的默认方式

        Master写入binLog的过程是同步的，无需等待成功直接返回给客户端，无需等待binLog;
    
        异步复制引入问题：binLog在传递给slave过程中，Master不担心Slave的数据是否写入成功，Master和Slave之间存在网络时延，或者Master出现故障数据还未复制过去，这种方式会造成数据丢失
        
        优点：效率很高

(2) 同步复制

        对于同步复制方式而言，Master主机将事件发送给Slave主机会触发等待，直到所有的Slave返回数据复制成功的信息给Master；

        同步复制优点： 非常安全

        缺点：效率相较于其它两种最差

(3) 半同步复制 

        对于半同步复制的方式而言，Master将主机事件send给Slave主机会触发一个等待，直到其中一个Slave节点返回复制完成的信息给Master，如果网络延迟等问题造成了Slave未返回确认事件，超过了Master设置的时间，半同步复制降级为异步复制;

        半同步复制优点：比较中和，有超时机制

        缺点：比较中和，损耗Master的性能
--------------------------------------------------------------------------------------------------------------

主从时延如何查看：
       
      因为slave是拷贝的一方，master是被拷贝的，所以时延主要关注对象是slave
       
      show slave status;           # 参数Seconds_Behind_Master参数取值有如下：（a）0 主从复制良好 （b）NULL 表示IO线程、复制线程有一个发生故障 （c）整型数  数字越大，时延约严重


主从时延的原因：

    1） 硬件原因：slave的机器配置低

    2） 软件原因：（a） master执行一个巨大的事务  （b）master是多线程写入， slave是单线程同步 （c）锁冲突   

    3） 网络原因： 网络延迟，日志较大，slave的数量过多

根据主从时延的原因采取的措施：

    1） 硬件原因：slave采用高配

    2） 软件原因：（a）大事务进行拆分，分批的更新DB （b）多线程的MGR复制架构，需要关注磁盘IO情况iostat命令查看 （c）抓processlist或查看information_schema查看锁及相关的事务

    3)  网络原因：减少slave的数量 <= 5，物理机之间的延迟不可能消除，只能通过方式减小，如通过缓存等方式
```
# 二、分库分表
## 2.1 分库分表概述
参考链接 https://zhuanlan.zhihu.com/p/347770372?utm_id=0
```
分表的一般是表的记录数 > 200w的时候需要 分表;          (垂直、水平分表)

(1) Mycat技术入门

(2) Mycat核心配置

(3) Mycat的分片

(4) Mycat的管理和监控
```

## 2.2 垂直拆分
```
(1) 垂直分库：以表为依据，根据业务将不同表拆分到不同库

   
```
# 三、读写分离基于主从复制
```
(1) 读写分离概述

(2) 1 master 1 slave 读写分离

(3) 2 master 2 slave 读写分离
```
## 3.1 读写分离的概述
```
读写分离 是指对DBMS的Insert、Update、Delete操作在Master上， Select操作在Slave上;  即主库写，从库读

读写分离的实现    Client -------------Mycat(中间层，语句判断)----------Mysql服务Master
                                                          |----------Mysql服务Slave

具体实现：通过Mycat的schema.xml配置
```
## 3.2 1 master 1 slave 读写分离
