> 函数概念：是Mysql内置的一段可以直接被另一段程序直接调用的程序或代码
> Mysql的函数分类： （1）字符串函数 （2）数值函数 (3) 日期函数 （4）流程函数
# 一、Mysql的函数
## 1. 字符串函数
```
字符串拼接         Concat(s1, s2, ..., sn)    将s1,s2一直到sn拼接成一个字符串

转换成小写         Lower(str)                 将str中所有字符转化成小写

转换成大写         Upper(str)                 将str中所有字符转化成大写

用特定字符填充到特定长度 Lpad(str, n, pad)     左填充 用字符串pad对str的左边进行填充，直至str的长度达到n

用特定字符填充到特定长度 Rpad(str, n, pad)     右填充 用字符串pad对str的右边进行填充，直至str的长度达到n

去除空格           Trim(str)                  去除str字符串的尾部头部的空格

截取字符串         Substring(str, start, len) 截取字符串从start位置截取len的长度

简单应用：

企业员工的工号为5位数，不足5位的前面全部填充0，例如工号1的员工工号00001

Update employees Set workno = Lpad(workno, 5, '0');                 # 执行此Sql语句即可完成需求
```
## 2. 数值函数
```
向下取整       Floor(x)                 参数x向下取整

向上取整       Ceil(x)                  参数x向上取整

取模操作       Mod(x, y)                参数x对y取模

随机数         Rand()                   随机数的范围[0, 1]

四舍五入       Round(x, y)              参数x四舍五入的值，保留y位的小数

简单应用：

数据库生成一个6位数的随机验证码

Select Lpad(Round(Rand() * 1000000, 0), 6, '0');         # Rand生成的随机数在0-1之间 乘的结果是含小数的所以取整 可能小于6位 所以Lpad进行填充
```
## 3. 日期函数
```
当前日期                         Curdate()

当前时间                         CurTime()

当前日期和时间                   Now()

获取某个日期属于哪一年           Year(date) 

获取某个日期属于哪一月           Month(date)

获取某个日期属于哪一日           Day(date)

当前日期/时间 + expr的时间       Date_Add(date, Interval expr type)                # Interval 是固定的写法  expr是一个指定变量  type是日期单位

计算两个日期相差的天数           DateDiff(date1, date2);

简单应用举例：
从现在起往后推70天/月/年
Select Date_Add(now(), Interval 70 day);

Select Date_Add(now(), Interval 70 month);

Select Date_Add(now(), Interval 70 year);

Select Datediff('2023-06-25', '2022-09-27');         # 计算出来的是正值

查询员工的入职天数，并根据入职天数进行倒序排序

Select name, Datediff(Curdate(), entrydate) as '入职天数' from employees Order By '入职天数';  # 其中entrydate为表中的入职日期
```

## 4. 流程控制函数
```
If(Val, t, f)                      # 如果Val表达式为true，则返回t，否则返回f

IfNull(Val1, Val2)                 # 如果Val1表达式不为空，则返回Val1，否则返回Val2

Case When [val]                    # 如果val1表达式为true，返回res1, 否则返回default
 Then
     [res1]
 Else 
     [default]
End

Case [expr] When [val]             # 如果expr的值为val1，返回res1, 否则返回default
 Then
     [res1]
 Else 
     [default]
End

简单示例：
Select if(false, 'Ok', 'Error'); 

Select ifNull('Ok', 'Default');

Select ifNull('', 'Default');

Select ifNull(null, 'Default');        # 同上等价

# 需求 在员工表中查找员工工作地址和姓名(北京/上海--->一线城市 其它--->二线城市)
Select name,

(case workaddress when '北京' then '一线城市' when '上海' then '一线城市' else '二线城市' end) as '工作地址'

From employees;

# 分数表 >=85 优秀 >=60 及格 其它 不及格

Select id, name,

 (case when math >= 80 then '优秀' when math >= 60 then '及格' else '不及格' end) As '数学成绩',

 (case when english >= 80 then '优秀' when english >= 60 then '及格' else '不及格' end) As '英语成绩',

 (case when Chinese >= 80 then '优秀' when Chinese >= 60 then '及格' else '不及格' end) As '语文成绩',

From Scores;
```
<hr/>

> 约束：作用于表中字段上的规则，用于限制存储在表中的数据
# 二. 约束
## 2.1 约束的概述
```
约束的目的： 保证数据的正确性、有效性、完整性

分类：
      非空约束  Not NULL      该字段不能为NULL

      唯一约束  Unique        保证该字段的所有数据不能重复

      主键约束  Primary Key   唯一且非NULL，唯一ID                        # 默认建表应该指定 Auto Increment
 
      默认约束  Default       保存数据时指定默认值

      检查约束  Check         保证字段数据满足一定条件                    # Mysql 8.0.16版本后支持

      外键约束  Foreign Key   保证两张表之间数据的完整性和一致性          # 用于两表之间

注意点：
    约束作用用表中的字段上, 可以在创建表 / 修改表的时候添加约束 

简单示例:   创建表中除了字段与字段间的，之外别的不需要加，且列明第一个被书写的

Create Table User (
    id int Primary Key Auto Increment comment '主键',

    name varchar(10) Not Null Unique comment '姓名',

    age int  Check(age > 0 && age <= 120) comment '年龄',

    status char(1) Default '1' comment '状态',

    gender Char(1) comment '性别'
)comment '用户表';
```
## 2.2 外键约束
```
外键是子表某一个字段是关联某一个父表的字段;

##### 添加约束的方式
Create Table 表名(
    字段名 数据类型,
    ...
    [Constraint] [外键名称] Foreign Key(外键字段名) References 主表(主表名称)
);


Alter Table 表名 Add Constraint 外键名称 Foreign Key(外键字段名) References 主表(主表列名);

##### 删除约束的方式

Alter Table 表名 Drop Foreign Key 外键名称;


外键约束： 保证两张数据表之间的一致性和完整性（验证此话）

实例：

表1员工表     id   name   job     salary     entryDate  dept_id(部门ID)

              
表2部门表     id  deptname           


解释： 
       1） 表1员工表的最后一个字段dept_id是和表2部门表id一一对应                    # 这样仅仅是存在逻辑上的关系，并未在数据库层面实现关联

       2） 部门表2称为主表（父表），员工表1称为从表（子表）

       3） 如果对部门表2 进行数据的删除，并不会影响表1，这是不对的，所以为了避免这样的情况，才有了外键

建立外键的表是子表，外键关联的表称为主表，有了外键，对主表的操作子表就有了对主表的限制, 不能随意删除;
```

## 2.3 外键约束的Delete、Update行为
```
1.  No Action  父子表不能改            当在父表中Delete、Update记录时，首先检查该记录是否有对应的外键，如果有不允许Delete、Update记录（Mysql默认）

2.  Restrict   父子表不能改            当在父表中Delete、Update记录时，首先检查该记录是否有对应的外键，如果有不允许Delete、Update记录(Mysql默认同上)

3.  Cascade    父子表同时改            当在父表中Delete、Update记录时，首先检查该记录是否有对应的外键，如果有，则同时Delete、Update在子表中的记录

4.  Set NULL   父表D子表设置为NULL     当在父表中Delete对应记录时，首先检查记录是否有对应的外键，如果有，则设置子表该外键字段的值为null（前提该字段可以取NULL）

5.  Set Default父表D子表设置为默认值   当在父表中Update记录时，子表将外键字段设置为一个默认值（Innodb存储引擎不支持）

Alter Table 表名 Add Constraint 外键名称 Foreign Key(外键字段) References 主表名(主表字段) On Update Cascade On Delete Cascade;    # 就是增加外键约束后再加些内容
```