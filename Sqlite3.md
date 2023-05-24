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

## 1.2 sqlite3命令
```
(1) 查看所支持的命令
    .help

(2) 查看命令提示符的默认设置
    .show

(3) 具体命令的意义
    查看菜鸟教程的Sqlite命令

(4) Sqlite的单行注释 --注释内容
    多行注释 /* 注释内容 */

(5) Sqlite的语句都以";"结尾，且Sqlite不区分大小写
```
<hr/>

## 1.3 数据库的基本操作
```
(1) 创建新数据库或打开已存在数据库
sqlite3 *.db                                # db存在则打开，db不存在创建并打开;  不存在的情况下，创建了db但什么也没做直接退出也不会保存；
.open *.db                                  # 同上

(2) 数据库的操作
.databses                                   # 查看当前数据库是否在数据库列表中        
.table                                      # 列出当前db中的表有哪些
.schema                                     # 更详细的列出该db中的index、table、trigger等的结构
.header on                                  # 查询之前先开启显示表头
.mode column                                # 比较pretty查看数据表
.width 10, 20, 10                           # 显示时指定列宽
    （2.1）对数据库的表的操作--------------创建表、修改表、删除表
    （2.2）对数据库的记录的操作------------新增行、修改行、删除行
    （2.3）查询----查询记录、查询表

(3) 备份数据库
sqlite3 testDB.db .dump > testDB.sql        # 备份数据库testDB.db到ASCII文本文件testDB.sql中

sqlite3 testDB.db < testDB.sql              # 从ASCII文本文件testDB.sql中恢复数据

(4) 退出数据库
.exit 或 .quit 

sqlite3数据库操作语句： DCL、DML、DDL语句全得以";"结尾
```
## 1.4 sqlite数据库管理系统(进程)还支持附加、分离数据库的操作
```
（1）查看当前已加载了几个数据库
    .database

（2）数据库的附加操作-------同时打开多个数据库
    attach database 数据库名 as newDBName 

（3）数据库的分离操作-------断开当前的数据库
    detach database newDBName

attach数据库： 如果数据库不存在则新建，否则把已存在的数据库文件名与别名newDBName绑定一起;
              已打开的数据库和想被attach进来的数据库必须在同一文件夹下

detach数据库： 如果DB是在内存中或者DB是临时的数据库，detach的动作会使得DB被destroy，且内容会丢失
```

# 二 数据表（主要以列方式）、记录项（主要以行的方式）的基本操作
## 2.1 数据表的操作
```
(1) 创建数据表
create table stuInfo(
    id integer primary key NOT NULL,                 # id 这一列作为主键
    name text NOT NULL,
    age integer NOT NULL,
    addr text NOT NULL
); 

(2) 修改表----主要以列的方式看一张表
    (a) 重命名表名称
          alter table stuInfo rename to stu_Info;           

    (b) 给表新增字段
          alter table stu_Info add city text;

    (c) sqlite3不支持对某一列进行重命名、删除

    (d) 备份一张表
          create table stuInfo as select* from stu_Info;

    (e) 删除表
          drop table stud_Info;
          drop table db_name.stud_Info;                      # 删除某个数据库的某张表
```
## 2.2 记录项的操作
```
（1）插入操作
    （a） 全量插入
     insert into 表名 [(column1, column2, column3,...columnN)]       
                VALUES (value1, value2, value3,...valueN);
   
     insert into 表名 VALUES (value1, value2, value3,...valueN);        # 全量插入可省略字段名

    （b） 部分插入---必须指定字段名
     insert into 表名 (column1, column3, column5)
                 VALUES (value1, value2, value3);

     (c) 用另一个数据表的数据填充当前表
     insert into 表名1 [(column1, column2, column3,...columnN)]
                 SELECT column1, column2, ...columnN 
                 FROM 表名2
                 [WHERE condition];

 （2）修改操作
     （a） 根据特定条件修改某些记录项的值
      update stuInfo set addr = "Texas" where age > 18;        // 修改表stuInfo中age > 18的所有记录项使得addr = "Texas"

     （b） 修改全部记录项的值
      update stuInfo set addr = "Texas", age = 18;              // 修改表stuInfo中所有记录项的addr = "Texas", age = 18

 （3）删除数据项
     （a） 根据条件删除某些记录项
      delete from stuInfo where age > 18

     （b） 删除表中所有记录项 但不删除表结构
      delete from stuInfo 

 （4）查询数据项
     （a） 查询指定列的记录项
      select age, addr from stuInfo;      

     （b） 查询所有列的所有记录项
      select * from stuInfo;

     （c） 查询子句、查询条件如下
```
<hr/>

```
Sqlite支持的运算符
     （a）算法运算符 + - * / %

     （b）比较运算符 ==  =  <  <=  >   >=   <>        # <> 检查两个操作数的值是否相等，如果不相等则条件为真。    
                    !=    !<     !>                  # !非的意思 

      (c) 位运算符 & | ~  <<  >>                        # 位运算不支持!(非) 支持取反（~）


      (d) 逻辑运算符（关键字）
          AND     逻辑与 条件并列
          OR      逻辑或 
          NOT     逻辑取反
          IS      判断是否相等
          IS NOT  判断A是否不等B
          IS NULL 判断A是空为空
          IN (num1, num2) 判断字段A是num1、num2特定值的数据记录项
          BETWEEN num1 AND num2 某个字段在区间num1和num2之间

          GLOB:   glob与like用法一致，glob对大小写敏感
          LIKE：  Like运算符通常用于某个值 + 通配符的相似值进行比较，Like不区分大小写
          UNIQUE：查询去掉重复的记录项
          ||：    str = str1 + str2; 连接两个字符串
```
## 2.3 select查询的子句
### 2.3.1 select支持查询的语句
```
(1) select支持查询表达式
    select (15 + 6) as add

    select CURRENT_TIMESTAMP;

(2) select支持查询函数的最终调用---内置函数 avg(), sum(), count()等等
    select count(*) as "records" from stuInfo;
    
    select datetime('now', 'localtime');          // 获取本地时间
    
(3) select支持查询数据表
```
### 2.3.2 select查询子句的分类
```
(1) where 子句
where子句通常结合比较运算符、逻辑运算符一起使用

(2) Like  子句----正则模糊查询、不区分大小写
Like正则通配符： 
    %: 代表任意多个字符
    _: 代表一个单一字符
Where salary Like '200%'                   # 查找salary字段以200开头的所有记录项

Where salary Like '%200%'                  # 查找salary字段任意位置包含200的所有记录项

Where salary Like '_00%'                   # 查找salary字段第2、3位数字为0的所有记录项

Where salary Like '%2'                     # 查找salary字段最后1位数字为2的所有记录项

Where salary Like '2_%_%'                  # 查找salary字段以2开头长度至少为3个字符的所有记录项

(3) Glob  子句----区别Like: 区分大小写 通配符不同 其余一致
Glob的正则通配符：
    *: 代表任意多个字符
    ?: 代表一个单一字符

(4) Limit 子句
Select age, addr From stuInfo Limit 6;                                                # 提取从第1行--第6行的表中记录项，起始点第一行 查询前6行的信息

Select age, addr From stuInfo Limit 3 Offset 2;                                       # 提取从第3行--第5行的表中记录项，起始点第2 + 1 = 3行 查询前3行的信息

(5) Having 子句-------基于group by子句创建分组的结果集上再次设置条件
SELECT column1, column2
FROM table1, table2
WHERE [ conditions ]
GROUP BY column1, column2
HAVING [ conditions ]
ORDER BY column1, column2

实例： Select * From stuInfo Group By name Having count(name) > 2;                     # group by的结果集上再填条件 + having 条件
```
### 2.3.3 select分组查询、按序查询
```
(1) Group By-----在where语句之后，order by语句之前
Select name,Sum(salary) From company Group By name Order By name DESC;                # 名字分组 名字降序的结果

(2) Order By-----在语句的结尾
Select * From company Order By name desc, salary asc;                                 # 先按名字进行降序排列，再按照工资进行升序排列

(3) 关键字Distinct
select distinct addr, age from stuInfo;                                               # 去重查询 结果集addr、age这两列的字段是没有重复记录的
```