> DDL 数据定义语言  定义数据库、数据表、字段

> DML 数据操作语言  针对数据表的增删改

> DQL 数据查询语言  针对数据表的查询

> DCL 数据控制语言  针对库、表的访问权限
# 一、DQL
## 1.1 select单表查询
```
-----------------------------------单表查询框架-------------------------------------------
查询语句框架                              查询语句的执行顺序

Select                                    From                    
      字段列表                                 表名列表
From                                      Where
      表名列表                                 条件列表
Where                                     Group By
      条件列表                                 分组字段列表
Group By                                  Having
      分组字段列表                             分组后条件列表
Having                                    Select---------------------------------------
      分组后条件列表                           条件列表---------------------------------
Order By                                  Order By
      排序字段列表                             排序字段列表
Limit                                     Limit 
      分页列表                                 分页列表
-----------------------------------单表查询框架-------------------------------------------

单表查询： 
（1） 基础查询

      （a）查询多个字段
 
           Select 字段1, 字段2, ... From 表名;

           Select * From  表名;                                              # 实际工作中不推荐

       (b) 查询时设置别名

           Select 字段1 [AS 别名1], 字段2 [AS 别名2] ... From 表名;           # 起别名的时候AS可以省略

       (c) 去掉重复记录

           Select Distinct 字段列表 From 表名;

（2）条件查询【where】

条件中的比较运算符                

比较运算符          功能                                               条件的组合

>                                                                     And 或 &&                    

<                                                                     Or 或 ||

>=                                                                    Not 或 !

<=

=

<> 或 !=             不等于的两种写法

Between ... And ...  [min, max] 是一个闭区间，如果放入的值[max, min]，则不会查询到结果

In(...)              在（）中提供的值进行选择

Like占位符           模糊查询（% 多个字符 _ 单个字符）

Is NULL              是NULL的记录

（3）聚合函数(count max min avg sum)

        (a) 聚合函数是将一列作为一个整体，进行纵向的计算 【列作为整体】

        (b) 格式：Select 聚合函数(字段列表) From 表名;

        (c) 聚合函数主要是为了Group By分组查询准备 And NULL值不参与聚合函数的运算

统计整张表的数据
         Select Count(*) From 表名;

         Select avg(某个字段) From 表名;

（4）分组查询【Group By】

        语法格式：
             Select 字段列表 From 表名 Where 条件列表 Group By 分组字段名 Having 分组后的过滤条件

### Where条件和Having条件区别：
       （I）执行时机不同： Where条件是对分组之【前】条件进行条件过滤，不满足Where的条件的不会参与到Group By的分组中;
        
                          Having条件是对分组之【后】结果进行条件过滤;

       (II) 能否使用聚合函数： Where 不能使用聚合函数

                          Having可以使用聚合函数    

分组通常要结合聚合函数使用：(一般按哪个字段分组就查询哪个字段、查询字段的聚合函数，不然分组将没有任何意义) 

需求： 查询年龄小于45岁的员工 并根据工作地址进行分组 获取员工数大于等于3的工作地址

Select workaddress, count(*) As '工作地址个数' From employees Where age < 45 Group By workaddress Having count(*) >= 3;            # count(*) 统计员工个数
   
（5）排序查询【Order By】
格式：
      Select 字段列表 From 表名 Order By 字段1 排序方式,  字段2 排序方式;                       #排序方式 ASC 升序 DESC 降序

注意点：
      当多个字段进行排序的时候，顺序先按第一个字段排序，当第一个字段值相同的时候，再按第二个字段排序;

（6）分页查询【Limit】----不同的DBMS方式不同

格式：
     Select 字段列表 From 表名 Limit 起始索引, 查询记录数;   

起始索引默认从0开始， 起始索引 = （查询页码 - 1）* 每页显示记录数;

如果查询的是第一页数据，则起始索引可以省略，直接写为Limit 10;                              # 查看第一页10条数据

示例：
     查询第1页员工数据，每页显示10条记录

     Select * From  employees Limit 0, 10;                                              # 起始索引 = (1 - 1) * 10 = 0;
     
     查询第3也员工数据，每页显示8条记录 
 
     Select * From  employees Limit 16, 8;                                              # 起始索引 = (3 - 1) * 8 = 16;
```
## 1.2 select多表连接查询
```
-----------------------------------多表查询框架-------------------------------------------
(1) 笛卡尔乘积  A表的每一行记录匹配B表的每一行记录 （实现的完全连接）
select count(*) from beauty as '美女';

select count(*) from boys as '帅哥';

select name,boyName from beauty, boys;                              # 查询结果就是前面两个count查询结果的乘积

(2) 等值连接---通过where条件及A、B两表相同的ID作为筛选条件
select name,boyName from beauty, boys where beauty.boyfriend_id = boys.id;     # 等值查询条件最好用表名进行限定 易产生歧义

Select e.last_name, e.job_id, j.job_title From employees AS e, jobs AS j Where e.job_id = j.job_id;   # 给表名起别名

# 查询有奖金的员工名、部门名、奖金---- 分析语句 （1）要查询的字段 （2）查询隐藏条件等值连接 （3）有奖金即奖金字段不为空 IS NOT NULL
Select last_name, deparment_name, commission_pct
From employees AS e, departments AS d
Where e.location_id = d.location_id
And e.commission_pct IS NOT NULL

# 查询城市名中第二个字符为'o'的部门名和城市名    分析语句 （1）要查询的字段 （2）查询条件隐藏等值连接 （3）城市名中第二个字符为'o' 模糊查询Like
Select department_name,city
From departments AS d, location AS l
Where d.location_id = l.location_id
And city Like '_o%';

# 查询每个城市的部门个数                        分析语句 （1）要查询字段  （2）查询条件隐藏等值连接 （3）每个城市 意味着按城市分组Group By
Select Count(*) AS 个数, city
From departments AS d, location AS l
Where d.location_id = l.location_id
Group By city;

# 查询有奖金的每个部门的部门名和部门的领导编号和该部门最低工资  分析语句 (1) 查询字段（如何表述最低工资） （2） 查询条件隐藏等值连接  （3）有奖金的、每个部门
Select department_name, d.manager_id, MIN(salary)
From employees AS e, departments AS d
Where e.department_id = d.department_id 
And commission_pct IS NOT NULL
Group By department_name, d.location_id;

# 查询每个工种的工种名和员工个数，按员工个数降序
Select job_title, Count(*)
From employees AS e, jobs As j
Where e.job_id = j.job_id
Group By job_title
Order By Count(*) desc;

总结：
（a）多表等值连接的res = 多表的交集部分
（b）n表连接，至少需要n-1个连接条件
（c）多表的顺序可以随便，最好给表起别名
（d）所有的连接查询都可以搭配查询子句 如：分组、排序、筛选等

(3) 连接分类：
 
内连接：
      等值连接
      非等值连接
      自连接

外连接：
      左外
      右外
      全外                                                       # Mysql不支持全外连接

交叉连接

（4）非等值连接
# 查询员工的工资和工资所属的级别                                   # 分析语句： 工资所属级别是个区间 salary属于哪个区间就是哪个等级
select salary, grade_level
From employees AS e, job_grades As g
Where salary Between g.lowest_sal And g.highest_sal;

(5) 自连接[只涉及单个表]
# 查询员工名和对应的领导名称                                       # 分析语句： last_name 员工名  employee_id 员工编号 manager_id 经理编号
# 把上面的三个字段的查询结果既作为员工表、又作为领导表; 当employee_id = manager_id即为查询结果
Select e.employee_id, e.last_name, m.employee_id, m.last_name
From employees AS e, employees AS m
Where e.employee_id = m.manager_id;
```
# 二、DDL(定义数据库、数据表、字段)
## 2.1 DDL针对数据库
```
(1) 创建DB
Create Database [IF NOT EXISTS] baibing [Default Charset 字符集] [Collate 排序规则];              # 推荐字符集 utf8mb4 （utf8支持3字节 但有些字占4个字节 存不下）

(2) 使用DB
Use baibing;

(3) 查看所有DB
Show Databases;                         

(4) 删除DB
Drop Database [IF EXISTS] baibing;

(5) 查询当前所处的DB
Select DataBase();
```
## 2.2 DDL针对数据表
```
(1) 查询当前数据库的所有表
Show tables;

(2) 查询数据表结构
desc 数据表名;

(3) 查询数据表的创建语句
Show Creat Table 数据表名;

(4) 数据表的创建语句
create table 库名(
   列名1 列类型 [属性] [索引][Comment='注释内容'],
   列名2 列类型 [属性] [索引][Comment='注释内容'],
   ......
   约束
)[表类型][字符集][Collate='排序规则'][Comment='注释内容'];
```
## 2.3 DDL针对数据表结构修改
```
(1) 重命名表名称--------Alter Table 旧表名 Rename To 新表名
Alter Table t1 Rename To t2;

(2) 增加表字段--------Alter Table 表名 Add 字段名 列属性
Alter Table t2 Add age int(11);

(3) 修改表中字段的类型、约束------Alter Table 表名 Modify 字段名 列属性
Alter Table t2 Modify age VARCHAR(11);                                  # modify 只能修改字段类型和约束，不能用来字段重命名

(4) 修改表中字段名称------------Alter Table 表名 Change 旧字段名 新字段名 列属性[]
Alter Table t2 Change age age1 VARCHAR(11);                             # change 只能修改字段名称，不能修改字段类型、约束

(5) 删除表的字段--------Alter Table 表名 Drop 字段名
Alter Table t2 Drop age1;

(6) 查看表结构
Desc t2;                                                                # desc 显示表结构

(7) 查看当时创建表的定义语句
Show Create Table t2;                                                   # 查看数据表的创建语句

Show Create Database baibing;                                           # 查看数据库的创建语句

(8) 删除表-------------Drop Table If Exists 表名
Drop Table [If Exists] t2;                                              # 完全删除 什么也不保留

Truncate Table 表名;                                                    # 只清空数据 不删除表结构
```

# 三、DML语言主要对数据表进行增删改
```
(1) 新增记录
  （a）给指定的字段添加数据

    Insert Into 表名 (字段1, 字段2, 字段3, ...) Values('值1', '值2', '值3', ...);

    示例：
        Insert Into grade('name') Values('John');

        Insert Into grade('name', 'pwd', 'sex') Values('John', '111', '女');

  （b）给全部的字段添加数据
    Insert Into 表名 Values('值1', '值2', ......);
     
    示例：
        Insert Into grade Values('Tom', '111', '男', '2022-08-10', '云南');                    # 全配置 可以省略字段名


   (c) 批量添加数据

    （I）批量给特定字段添加数据  Insert Into 表名 (字段1, 字段2, 字段3) Values('值1', '值2', '值3'), ('值a', '值b', '值c'), .......;

    （II）批量给所有字段添加数据 Insert Into 表名 Values('值1', '值2', ......), ('值a', '值b', ......), .......;

(2) 更新记录
   （a）修改单个字段
         Update 表名 Set 列名1 = value1 Where 条件

   （b）修改多个字段
         Update 表名 Set 列名1 = value1, 列名2 = value2, ...... Where 条件

        示例： Update student Set name = 'xiaoyu', date = '2023-05-30' Where id = 1;

   （c）修改表中某个字段的所有值

         Update 表名 set 字段1 = 值1;                            # 不带where条件即修改该整张表中所有的值

(3) 删除记录
        Delete From student;                     # 删除表中全部的数据，但不会删除表结构

        Delete From student Where id = 1;        # 删除指定数据行

注意点：
       delete语句条件可以有也可以没有，如果没有删除表中全部的数据，但不会删除表结构;
       delete语句不能删除某一个字段的值（可以使用Update将某一个字段的值置为NULL）

##
delete和truncate对比：
    相同点 都能删除数据，都不会删除表结构 
    不同点 （a）truncate 重置表中自增列、计数器会归零;  （b）truncate 不会对事务产生影响;
```
# 四、DCL语言
## 4.1 DCL用户管理
```
Mysql定位一个用户通过：  主机地址 + 用户名 = 唯一用户;                localhost表示只能本机访问

（1） 查询用户
   use mysql;            
   select * from user;  

 (2)  创建用户
    Create User '用户名'@'主机名' Identified By '密码';                                    # 主机名可以用 % 代替，表示可以访问在任意主机上访问数据库

 (3)  修改用户密码
    Alter User '用户名'@'主机名' Identified With mysql_native_password By '新密码';        # mysql_native_password指的是Mysql加密方式

 (4)  删除用户
    Drop User '用户名'@'主机名';
```
## 4.2 DCL权限控制
```
DCL的权限有很多常见如下：
    权限                       说明

ALL, ALL PRIVILEGES            所有权限

SELECT                         查询数据

INSERT                         插入数据

DELETE                         删除数据

UPDATE                         更新数据

ALTER                          修改表权限

DROP                           删除数据库、数据表、视图

CREATE                         创建数据库、数据表权限

（1） 查询用户权限

Show Grants For '用户名'@'主机名';

（2） 授权

Grant 权限列表 On 数据库.表名 To '用户名'@'主机名';

（3） 撤销权限

Revoke 权限列表 On 数据库.表名 From '用户名'@'主机名';

注意点：
     多个权限间可以用, 分割;
     授权或撤销权限时，数据库.表名可以使用*来进行通配，代表所有
```

# 五、存储过程和触发器
## 5.1 存储过程和触发器对比
```
Table、Index、View、Trigger、Procedure、Function等都会以某种形式存储在磁盘上; (因此可以对此 Create、Alter、Drop)

存储过程：Stored Procedure 是为了完成特定功能的SQL语句集;             # 编译后存储在DB中, 用户可以通过指定存储过程名称并给出参数（如果该存储过程有参数）来执行它

触发器：也是一种SQL语句集，主要通过事件触发而执行;                     # 编译后存储在DB中, 当关注的事件发生时会自动执行SQL语句集

mysql数据中存的是对存储过程、函数等的一些描述

创建的存储过程存储在------information_schema.routines

创建的触发器存储在--------information_schema.triggers

创建的视图存储在----------information_schema.views
```
<hr/>

## 5.2 存储过程
```
将事先编译好的SQL语句集【存储过程】进行调用，减少数据在DB和APP之间的传输，将SQL语句集进行封装;               

存储过程的作用：在DB层将SQL进行了封装;

存储过程优点：
    1）封装、复用 SQL语句集在一个存储过程中，需要的时候直接调用
    2）既接受参数、又返回数据 
    3）减少网络交互

存储过程的基本语法：
（I）定义存储过程
Create Procedure 存储过程名称([参数列表])                          ## 参数列表 [IN/OUT/INOUT 参数名 参数类型]
Begin
--SQL语句1;
--SQL语句2;
......
End;

(II) 调用存储过程
Call 存储过程名称([参数列表])

(III) 查看存储过程
Show Create Procedure 存储过程名称;

(IV) 查看所有的存储过程
Show Procedure Status

(V) 删除存储过程
Drop Procedure [IF EXISTS] 存储过程名称;

注意点：
    1）参数列表为空()必须写
    2）在shell终端中重置SQL语句的结束符                            --- Delimiter $$    表示存储过程End结束的时候以$$结束
    3）存储过程中可以包含事务
```
## 5.3 存储过程中的高阶语法--逻辑控制
```
在Begin和End插入逻辑控制语句:

1) if语句

If 条件1 Then
   ...
ElseIf 条件2 Then
   ...
Else
   ...
End If;

2) case-when语法
// 等值检查
Case caseVal            
     When whenVal  Then list1               # 当值caseVal = whenVal  执行list1
     When whenVal2 Then list2               # 当值caseVal = whenVal2 执行list2
     Else list3                             # 默认 list3
End Case;

// 条件检查
Case          
     When 条件1  Then list1               # 条件1成立  执行list1
     When 条件2  Then list2               # 条件2成立  执行list2
     Else list3                           # 默认 list3
End Case;

3）循环语句之while循环

While 条件 Do
    SQL语句列表...                        # 先判断条件，若为true则执行逻辑，否则不执行 
End While;

4）循环语句之repeat循环

Repeat
    SQL语句列表...                       # 类似do while 循环 先执行逻辑 然后再判断Util条件是否满足；
Until 条件
End Repeat;

5）循环语句之loop循环

[自定义开始标签:] Loop
     SQL语句列表...
End Loop[自定义开始标签];

Leave   自定义开始标签;                    # 退出指定标记的循环体 break
Iterate 自定义开始标签;                    # 直接进入下一次循环 continue
```
<hr/>

## 5.4 存储过程中存储函数----有返回值的存储过程
```
Create Function 存储函数名称 ([参数列表])

Return Type [模式]

Begin
      Sql语句列表
      Return ...;
End;

## 模式说明：
1）Deterministic: 相同的输入参数总是产生相同的结果
2）No Sql： 不包含SQL语句
3）Reads Sql Data: 包含读取数据的语句，但不包含写入数据的语句
```
## 5.5 存储过程中游标
```
游标的定义：临时的数据库对象，指向存储在数据库表中数据行的指针

游标作用(cursor): 存储查询结果集的数据类型，在存储过程和函数中可以使用游标对结果集进行循环处理

（1）声明游标
Declare 游标名称 Cursor For 查询语句;

（2）打开游标
Open 游标名称;

（3）获取游标记录
Fetch 游标名称 Into 变量1[, 变量2, ...]

（4）关闭游标
Close 游标名称;

实例： 员工表中创建一个存储过程，函数功能实现累加薪资最高几个员工的薪资值，直到薪资总和达到LimitTotalSalary参数的值，返回累加的人数给totalCnt
Create Procedure getCnt(IN LimitTotalSalary Double, Out totalCnt Int)

Begin
      Declare sumSalary double default 0;         # 记录累加工资
      Declare cursorSalary double default 0;      # 记录某一个员工的工资
      Declare empCnt Int default 0;               # 记录循环个数
  
      # 定义游标
      Declare empCursor Cursor For Select salary  From employees Order By salary Desc;
      # 打开游标
      Open empCursor;

      Repeat
          
            # 使用游标(从游标中获取数据)
            Fetch empCursor Into cursorSalary;

            Set sumSalary = sumSalary + cursorSalary;
            Set empCnt = empCnt + 1;

            Until sumSalary >= LimitTotalSalary 
     End Repeat;
   
     Set totalCnt = empCnt;
     
     # 关闭游标
     Close empCursor;
End;
```

## 5.6 触发器前言
```
触发器: Trigger是由事件来触发操作;       事件指的是insert、update、delete语句;        所有的触发器存在information_schema.triggers表中

触发器作用：当监视的表的发生了关注的动作后自动执行某些操作

1）触发器的定义
# 单个执行语句触发器定义：
     Create Trigger 触发器名称 Before | After                        --- before after指的是触发执行的时间
     触发条件                                                        --- insert / delete / update                                      
     On 表名 For Each Row                                            --- 任何一条记录上的操作满足就会触发该触发器
     执行语句                                                        --- 触发器触发后的执行程序

# 多个执行语句触发器定义：
     delimiter &&
     Create Trigger 触发器名称 Before | After                        --- before after指的是触发执行的时间
     触发条件                                                        --- insert / delete / update                                      
     On 表名 For Each Row                                            --- 任何一条记录上的操作满足就会触发该触发器
     Begin
         执行语句列表
     End
     &&
     delimiter ;                                                    ---- 针对触发器、存储过程的多条执行语句情况 需重新定义结束符标志"&&" 最后再改回来

2）查看已存在的触发器
show triggers \G                                                    ---- 查看DB中所有的触发器; \G 表示的就是; 

select * from information_schema.triggers;                          ---- 查看DB中所有的触发器; 所有的触发器均存储在information_schema.triggers下

select * from information_schema.triggers where trigger_name = '触发器名称';  ------查看指定的触发器

3）删除触发器
drop trigger 触发器名称;
drop trigger 数据库名称.触发器名称;
```