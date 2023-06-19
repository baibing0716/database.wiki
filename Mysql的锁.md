> 锁的粒度划分
1) 全局锁

2) 表级锁

3) 行级锁

查看当前DB的锁情况：
    Select Engine, Object_Schema, Object_Name, Index_Name, Lock_Type, Lock_Mode, Lock_Status, Lock_Data From performance_schema.data_locks;

查看因锁的互斥导致阻塞的语句情况：
    Show ProcessList;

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

不加锁的前提下完成一致性的数据库备份

mysqldump --single-transaction -u root -p 1234 db01 > D:/db01.sql;
```
<hr/>

# 2. 表级锁
```
（1） 表锁

      加锁： lock tables 表名 read/write;

      对表的操作;

      解锁： unlock tables; 或 客户端断开连接;       

read锁（共享锁）:  自身会话：不能写 可以读  其它会话: 不能写 可以读

write锁（独占锁）：自身会话：可以读 可以写  其它会话：不能写 不能读

（2） 元数据锁（系统自动控制，不需要显示使用）

MDL锁：（metadata lock）系统自己控制，在访问表的时候系统会自己添加;

MDL锁的目的：维护表的原数据的一致性; (体现方面：在表上有活动事务的时候，不可以对元数据进行写入操作，避免DML与DDL的冲突，保证读写的正确性)

MDL中metadata: 指的表的结构

MDL锁的实现：
       当对table进行Insert、Delete、Update、Select加的是MDL读锁(共享);

       当对table结构进行变更 alter table add / modify 加的是MDL写锁(排他锁);

（3）意向锁

为了避免DML(Insert、Delete、Update)执行的时候，行锁和表锁冲突，InnoDB引擎中加入了意向锁，主要作用：意向锁使得表锁不需要检查每行数据是否有加锁;

分类：
    意向共享锁(Intention Share  IS):  由语句  select ...... lock in share mode 添加;     与表锁共享锁(read)兼容, 与表锁排他锁(write)互斥

    意向排他锁(Intention Exculsive IX): 由语句 insert、delete、update、select ...... for update添加; 与表锁的read、write锁都互斥，但与其它意向锁之间不会互斥
```
<hr/>

# 3. 行级锁
## 行锁在InnoDB存储引擎中，数据是基于索引组织，行锁是通过对索引项加锁来实现，而不是针对记录加锁
```
行级锁分为以下三类

(1) 行锁
锁住单个行记录的锁，防止其它事务进行Update和delete;                                              # 在RC、RR隔离级别下都支持

InnoDB中的行锁： 共享锁（S）、排他锁（X）， 这两种锁两两之间只有SS不会冲突，其余都会发生冲突

INSERT ......            排他锁         自动加锁

UPDATE ......            排他锁         自动加锁

DELETE ......            排他锁         自动加锁

SELECT ...... Lock In Share Mode;    共享锁         需要在Select语句后面加Lock In Share Mode

SELECT ...... FOR UPDATE;            排他锁         需要在Select语句后面加FOR Update

Select自然语句不会添加任何锁

针对唯一索引进行select, 且对已存在的记录进行等值查询，select语句会自动优化行锁

行锁是针对索引加的锁，不通过索引条件进行查询，那行级锁会升级为表级锁

(2) 间隙锁【Gap Lock】 针对索引

锁定索引记录间隙（不包含记录），确保索引记录间隙不变，防止其它事务在此间隙进行insert，产生幻读;     # 在RR隔离级别下都支持

等值查询（唯一索引）： 给不存在的记录加锁时，优化为间隙锁

等值查询（非唯一普通索引）：向右遍历时最后一个值不满足查询需求时， Next-Key锁降级为Gap Lock

范围查询（唯一索引）： 会访问到不满足条件的第一个值为止

(3) 临键锁【Next-Key Lock】

行锁和间隙锁种组合, 在锁住数据的同时，并锁住在数据前面的间隙Gap;                                  # 在RR隔离级别下都支持
```