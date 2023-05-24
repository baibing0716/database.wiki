# 一、sqlite3数据库
## 1.1 数据类型
```
(1) integer: 带符号的整型(8字节)

(2) real:   浮点型（8字节）

(3) text:   字符类型，编码集（UTF-8、UTF-16），大小无限制

(4) blob: 任意类型的数据，大小无限制; (binary large object)二进制对象大小，使用二进制保存数据

(5) null: 表示空置
```
<hr/>

## 1.2 数据库的基本操作
```
(1) 创建新数据库或打开已存在数据库
sqlite3 *.db                                # db存在则打开，db不存在创建并打开;  不存在的情况下，创建了db但什么也没做直接退出也不会保存；

(2) 数据库的操作
.table                                      # 列出当前db中的表有哪些
.schema                                     # 更详细的列出该db中的index、table、trigger等的结构
.header on                                  # 查询之前先开启显示表头
.mode column                                # 比较pretty查看数据表
    （2.1）对数据库的表的操作--------------创建表、修改表、删除表
    （2.2）对数据库的记录的操作------------新增行、修改行、删除行
    （2.3）查询----查询记录、查询表
(3) 退出数据库
.exit 或 .quit 

sqlite3数据库操作语句： DCL、DML、DDL语句全得以";"结尾
```

## 1.3 数据表的操作
```
// (1) 创建数据表
create table stuInfo(
    id integer primary key,                 # id 这一列作为主键
    name text,
    age integer,
    addr text
); 

// (2) 修改表----主要以列的方式看一张表
   // (a) 重命名表名称
          alter table stuInfo rename to stu_Info;           

   // (b) 给表新增字段
          alter table stu_Info add city text;

   // (c) sqlite3不支持对某一列进行重命名、删除

   // (d) 备份一张表
          create table stuInfo as select* from stu_Info;

   // (e) 删除表
          drop table stud_Info;
```