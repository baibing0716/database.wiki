# 一、Mysql前言
## 1.1 Mysql前言
```
1. DBMS database management system 數據庫管理系統

2. DB database  數據庫（就是類似一本書）

3. table 一頁 

4. SQL structure query language(結構化查詢語言)
```
## 1.2 Mysql的知识点
```
（I）基础： SQL语言、Mysql提供内置函数、约束、多表查询、事务

（II）进阶：存储引擎、索引、SQL优化、视图\存储过程\触发器、锁、InnoDB核心、Mysql管理

（III）运维：日志、主从复制、分盘分库分表、读写分离
```
# 二、Mysql的服務的配置文件
```
主要点： 配置服务端的数据主要
D:\software\Mysql\Mysql\my.ini

Mysql的安裝目录

Mysql的存放目录

默认的存储引擎

Mysql 服务启动停止：

net start 服务名称

net stop  服务名称

Mysql的登录退出:

方式一： 通过Mysql的客户端登录（仅限于root用户）

方式二： mysql -h [主机名] -P [端口号] -u [用户名] -p[密码]

退出：
exit 或 ctrl + C
```
# 三、数据的基本使用
```
#（1） 显示当前DBMS中所有的数据库
show databases;

#（2） 打开指定的数据库
use 库名

#（3） 查看当前数据库的所有表
show tables;

#（4） 查看其它数据库的所有表
show tables from 库名

#（5） 创建表
create table 库名(
   列明1 列类型 [属性] [索引],
   列明2 列类型 [属性] [索引],
   ......
   约束
)[表类型][字符集];                       # ENGINE=INNODB Default Charset = utf8mb4;  指定存储引擎 指定字符集

#（6）查看服务器的版本
方式一： 登录到Mysql服务器
select version();
方式二： 没有登录到Mysql服务器
mysql --version
mysql -V
```
# 四、Mysql的语法规范
```
(1) Mysql不区分大小写; 建议关键字大写 表名、列名小写

(2) 每条命令都必须以分号;结尾

(3) 注释
单号注释：
       # 注释内容
       -- 注释内容       (--后面必须+空格) 
多行注释
/*
第一行
第二行
......
*/
```
# 五、Mysql的变量
```
(1) 系统环境变量

# 查看
Show [Session | Global] Variables;

Show [Session | Global] Variables Likes "......";

Show @@[Session | Global] 系统变量名;

# 设置
Set [Session | Global] 系统变量名 = 值;

Set @@[Session | Global] 系统变量名 = 值

(2) 用户自定义变量---------只针对session即当前会话
# 定义
Set @变量名1 = 值1 [, @变量名2 = 值2, ......];
Set @变量名1 := 值1 [, @变量名2 := 值2, ......];

# 查看
Select @变量名1, @变量名2, ......;

# 设置
Select @变量名1 = 值1 [, @变量名2 = 值2, ......];

Select 字段名 INTO @变量名1 From 表名;                              # Select count(*) int @num From account; 把account中统计的行数赋值给自定义变量num

(3) 局部变量------在Begin End语句块内
# 定义
Declare 变量名 变量类型 [Default ...];                              # 变量类型 INT BIGINT Char Varchar Date Time等

# 赋值同自定义变量一致但不需要加@
Declare localNum int default 0;
Select count(*) into localNum From account;
Select localNum;

# 查看也同自定义变量一致但不需要加@
```
# 六、Mysql的用户管理------本质是mysql中的user表的维护
```
// 用户管理的本质是对这张表的操作

(1) 创建用户------------Create User 用户名@主机地址 Identified By '密码'
Create User baibing@% Identified By '123456';                          # %表示无限制

(2) 修改密码------------修改当前用户的密码
Set Password = Password('666666');

(3) 修改密码------------修改指定用户的密码
Set Password For baibing = Password('666666');
Update mysql.user Set password = password('新的密码') where user = '用户名' and host = '主机地址';

(4) 修改用户名
Rename User baibing To bb;

(5) 删除用户
Drop User bb;
Drop User bb@主机地址;

// 用户权限管理------数据权限、结构权限、管理权限
数据权限： 增、删、改、查(select/update/delete/insert)

结构权限：结构操作(create/drop)

管理权限：用户操作权限(creat user/grant/revoke)

(1) 用户授权 All Privilege全部的库表权限
Grant All Privileges/权限列表 On 数据库.表名 To baibing;

(2) 查看权限
Show Grants For baibing[@主机名];                              # 查看指定用户的权限

(3) 撤销权限
Revoke All Privileges/权限列表 On 数据库.表名 From baibing;

(4) 刷新权限
flush privileges;

(5) mysql启动跳过权限认证
mysqld.exe --skip-grant-tables;                               # --skip-grant-tables 跳过权限认证

实例：忘记root的密码
首先修改 my.ini配置文件在服务端参数增加skip-grant-tables参数，同时把ship-grant-tables注释掉
重启Mysql服务
然后登陆Mysql
Update mysql.user Set authentication_string = password('123456') where user = 'root'[and Host = 'localhost'];
flush privileges;                                                                           # 就OK了
```
# 七、Mysql数据库的备份
```
# 备份一个库（粒度）
mysqldump -h 主机 -u 用户名 -p 密码 数据库 > 物理磁盘的路径/文件名.sql

# 备份数据库下的一张表
mysqldump -h 主机 -u 用户名 -p 密码 数据库 表1 > 物理磁盘的路径/文件名.sql

# 备份数据库下的多张表
mysqldump -h 主机 -u 用户名 -p 密码 数据库 表1 表2 表3 > 物理磁盘的路径/文件名.sql

# 导入数据库
source 文件名.sql                             # 导出的时候是一个库的sql文件

# 导入数据表
source 物理磁盘的路径/文件名.sql               # 导入的1张表多张表的sql文件
```