# 一、Mysql前言
```
1. DBMS database management system 數據庫管理系統

2. DB database  數據庫（就是類似一本書）

3. table 一頁 

4. SQL structure query language(結構化查詢語言)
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

方式二： mysql -h [主机名] -p [客户端] -u [用户名] -p[密码]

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
   列明1 列类型
   列明2 列类型
   ......
   约束
);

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
# 五、Mysql的用户管理------本质是mysql中的user表的维护
```
// 用户管理的本质是对这张表的操作

(1) 创建用户------------Create User 用户名 Identified By '密码'
Create User baibing Identified By '123456';

(2) 修改密码------------修改当前用户的密码
Set Password = Password('666666');

(3) 修改密码------------修改指定用户的密码
Set Password For baibing = Password('666666');

(4) 修改用户名
Rename User baibing To bb;

(5) 删除用户
Drop User bb;

// 用户权限管理
(1) 用户授权 All Privilege全部的库表权限
Grant All Privileges On *.* To baibing;

(2) 查看权限
Show Grants For baibing;                   # 查看指定用户的权限

(3) 撤销权限
Revoke All Privileges On *.* From baibing;
```