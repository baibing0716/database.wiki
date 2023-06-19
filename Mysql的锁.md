> 锁的粒度划分
1) 全局锁

2) 表级锁

3) 行级锁

# 1、全局锁
```
应用场景：对全库做备份，对所有的表进行锁定，保证获取视图的一致性，数据的完整性

加全局锁的影响：DDL、DML全部处于阻塞状态，但可以执行DQL语句; 数据库中数据不会发生变化了;

语法：
     加锁                  flush tables with read lock;        # 一个字也不需要改

     数据库备份            mysqldump -h 数据库所在IP -u 用户名 -p 密码 备份的数据库名称 > 备份后目标地址/文件名

                           mysqldump -h 192.168.10.205 -u root -p 1234  db01 > D:/db01.sql                  # 执行的时候退出mysql服务端 因为mysqldump是独立的exe文件，如果要备份的数据库并非远程的DB，可以不指定-h IP

     解锁数据库            unlock tables;                      # 一个字也不需要改


全局锁在主从复制引出的问题：
I）加锁在master上，备份master的期间会影响业务的更新，这样使得业务停摆

II）加锁在slave上，备份slave的期间slave无法同步master上的binlog，导致主从延迟

对于II的InnoDB引擎的解决方式加参数 --single-transaction参数完成不加锁的一致性数据备份

mysqldump --single-transaction -u root -p 1234 db01 > D:/db01.sql;
```

# 2. 表级锁
```

```