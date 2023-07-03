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
# 二、分库分表
## 2.1 分库分表概述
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
# 三、读写分离