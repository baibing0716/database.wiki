# 一、多表查询
## 1.1 多表查询
```
多表查询关系

多表查询分类及分类的查询

多表查询的实例
```

## 1.2 多表查询的关系
```
设计表的时候，考虑业务之间的关联，对表的创建
**********************************************************************************************
多 V 1

   示例： 一个部门对应多个员工，一个员工对应一个部门（部门和员工之间的关系）

   实现：在多的一方建立外键，指向一的一方建立主键

   员工表                                             部门表

     id    name     age     dept_id                   id         name

     1    张无忌     20      1                         1         研发部

     2    殷天正     55      2                         2         市场部

     3    周芷若     23      1                         3         财务部

     4    常遇春     39      3                         4         投资部

注意：
    通过员工表的新增dept_id字段作为Foreign Key关联部门表ID，形成了多V1的场景
**********************************************************************************************
1  V 1

    示例：一般是用于单张表的拆分（将一个大的表拆分为两个表）

    实现: 在任意的一方加入外键(并且将外键加上Unique属性)，关联的另一方为主键;              # 虽类似于多对一的场景，但1V1的场景中外键是Unique的保证1V1的关系

    用户表的拆分：

    （1） 用户基本信息表                                        (2)  用户的教育信息表                  
     id    name     age    gender     phone                    id    degree    major     primaryschool     middleschool    university   userid

     1     黄渤      42     男       1800000001                 1      本科     舞蹈       静安区第一小学    静安区第一中学    北京舞蹈学院    1

     2     冰凡      35     男       1800000002                 2      本科     表演       徐汇区第一小学    徐汇区第一中学    上海表演学院    2

     3     马云      55     男       1800000003                 3      硕士     戏剧       虹口区第一小学    虹口区第一中学    广东戏剧学院    3

     4     李逵      48     男       1800000004                 4      本科     英语       昆山区第一小学    昆山区第一中学    重庆英语学院    4

注意：
    用户的教育信息表中userid 和 用户基本信息表 是1V1的关系  userid必须建立外键约束 且 必须添加Unique约束
**********************************************************************************************
多 V 多

   示例： 学生与课程之间的关系（一个学生可以选多门课程，一门课程也可以被多个学生选择）

   实现：建立第三张中间表，中间表至少要包含2个外键，分别关联两方的主键

   学生表                                  中间表                                 课程表

     id    name     stuno                id   stuId    CourseId                id         name

     1    张无忌     2000100101           1     1        1                      1          Java

     2    殷天正     2000100102           2     1        2                      2          C/C++

     3    周芷若     2000100103           3     1        3                      3          Mysql

     4    常遇春     2000100104           4     2        4                      4          Hadoop
```

## 2.2 多表查询的分类及概述
```
1. 多表查询 主要是通过条件去除 无效的 笛卡尔乘积

2. 多表查询分类 （1) 子查询

               （2）连接查询

                       内连接： A与B的交集
                               
                               隐式内连接： Select 字段1, 字段2 From 表1, 表2 Where ...;

                               显示内连接： Select 字段1, 字段2 From 表1 [Inner] Join 表2 On 连接条件 ...;              # Inner可加可不加

                       外连接：
                             
                              左外连接： 查询左表的所有数据，包含A表与B表的交集部分  Select 字段列表 From 表1 Left [Outer] Join 表2 On 条件 ...;

                              右外连接： 查询右表的所有数据，包含A表与B表的交集部分  Select 字段列表 From 表1 Right [Outer] Join 表2 On 条件 ...;

                       自连接: 当前表与自身查询的连接，自连接的时候必须使用表的别名   Select 字段列表 From 表A 别名A Join 表A 别名B On 条件...;

                              自连接可以内连接查询 也可以是外连接查询                 

自连接查询实例员工表（想象成复制了一张表出来）：
员工A表                                                                员工B表    
id     name    age    job     salary      entryDate    mangageId        id     name    age    job     salary      entryDate    mangageId
1      金庸     88    总裁     200000      2000-01-01    null            1      金庸     88    总裁     200000      2000-01-01    null         
2      赵敏     19    开发     4000        2001-09-02    1               2      赵敏     19    开发     4000        2001-09-02    1
3      小昭     17    测试     3000        2002-08-05    2               3      小昭     17    测试     3000        2002-08-05    2
4      无忌     20    运维     3500        2003-03-01    2               4      无忌     20    运维     3500        2003-03-01    2
5      三丰     50    职员     2000        2004-05-03    1               5      三丰     50    职员     2000        2004-05-03    1

# (1) 查询员工及其所属的领导名字

Select a.name As '员工名字', b.name As '所属领导名字' From employees a, employees b on  a.id = b.mangageId;

# (2) 查询所有员工及其领导的名字，如果员工没有领导也需要查询出来 (自连接中的左外连接)

Select a.name As '员工名字', b.name As '所属领导名字' From employees a Left Outer Join employees b on  a.id = b.mangageId;
```
## 2.3 多表联合查询 和 多表的子查询
```
(1) 联合查询： Union查询就是把多次查询结果集合并， 从而形成一个新的总的查询结果

Select 字段列表1 from 表名1 ......

Union [All]  

Select 字段列表2 from 表名2 ......;                                             # 合并两个Sql查询结果

注意点：
     （a） 联合查询前提： 多张表列数、字段类型必须保持一致

     （b） Union 对合并的结果去重     
      
           Union All 只是简单将查询的结果结合在一起（并未去重）

示例： 需求 查询薪资 > 5000的员工 和 年龄 > 50岁的员工 全部查询出来
Select * from employees Where salary > 5000

Union 

Select * from employees Where age > 50;                  # 去重后的合并

(2) 子查询： SQL语句中嵌套Select语句，称为嵌套语句，又称子查询语句

      Insert/Delete/Update/Select * From 表名1 Where 列名1 = (Select 列名2 From 表名2);

   根据查询结果对子查询进行分类：

      （a） 标量子查询 （子查询的结果为单个值）

  示例： 需求 查询在"房东白"之后入职的员工
 
         需求分解： （1）查询"房东白"员工的入职日期  （2）再查询在"房东白"之后入职的员工
            
                     Select entrydate From employees Where name = "房东白";            # 查询结果就是一个 单个日期

                     Select * from employees Where entrydate > "上一句的查询结果";   

                     标量子查询的书写: Select * from employees Where entrydate > (Select entrydate From employees Where name = "房东白");

        标量子查询常用的操作符： =  <>  >  >=  <  <=   (Select的子语句查询到结果为一个单值)
         
      （b） 列子查询（查询结果为一列）

  示例： 需求 (1) 查询销售部和市场部所有员工的信息 （2）查询比财务部所有人都工资高的所有员工 （3） 查询比研发部的任意一人工资都高的员工信息
            
            Select * from employees where dept_id IN ( Select id from dept Where dept_id = '销售部' or dept_id = '财务部');         # 查询的结果是根据两种表来的

            Select * from employees where salary > ALL (Select salary From employees Where dept_id = (Select id From dept Where name = '财务部'));


        需求3的拆解：

           （1） 查询研发部所有员工的薪资  （2） 再查询比研发部任意员工的薪资高的员工信息

            Select salary From employees Where dept_id = (Select id From dept Where name = '研发部');

            Select * from employees where salary > ANY (Select salary From employees Where dept_id = (Select id From dept Where name = '研发部'));

        列子查询常用的操作符： IN、NOT IN、ANY、SOME、ALL   (Select的子语句查询到结果为一个单列)

                    IN        在指定集合中多选1

                    NOT IN    不在指定集合范围之内

                    ANY       在子查询中有任意一个满足即可（SOME同Any意义一样）

                    ALL       在子查询的结果中所有值都必须满足

      （c） 行子查询（查询结果为一行）

 示例： 需求 查询与"张无忌"员工薪资和领导相同的员工信息

-------------------------------多个字段的条件------------------------------
       Select * From employees Where (salary, managerid) = (Select salary, managerid From employees Where name = '张无忌');
-------------------------------多个字段的条件------------------------------

        行子查询常用的操作符： IN、NOT IN、=、<> (Select的子语句查询到结果为一个单行多列)

      （d） 表子查询（查询结果为多行多列）
    
        表子查询常用的操作符： IN(Select的子语句查询到结果为一个多行多列的临时表)

        示例：（1） 需求 查询与 “鹿杖客”和“鹤笔翁”薪资和职位相同的员工信息  （2）查询入职日期是2006/01/01之后的员工信息和部门信息

              （1.1）查询“鹿杖客”和“鹤笔翁”薪资和职位

                   Select job,salary From employees Where name = "鹿杖客" or name = "鹤笔翁";

               (1.2) 查询与 “鹿杖客”和“鹤笔翁”薪资和职位相同的员工信息

                   Select * from employees Where (job, salary) IN (Select job,salary From employees Where name = "鹿杖客" or name = "鹤笔翁");

                   不能用"="进行连接 因为子查询的结果是多行多列所以后半段为 表子查询的结果 只能用IN进行连接
---------------------------------------------------------------------------------------------------------------------------------------------------------

               (2.1) 查询入职日期 > 2006/01/01的员工信息

                   Select * From employees Where entrydate > 2006/01/01;                       # 作为查询临时表
             
               (2.2) 查询入职日期是2006/01/01之后的员工信息和部门信息

                   Select * From (Select * From employees Where entrydate > 2006/01/01) AS e Left Out Join dept As d On e.dept_id = d.id; 

                   # Left Join On 即使员工没有部分信息也应该查询出来
                   
   根据子查询的位置对子查询分类：

      （a）Where条件之后

      （b）From关键字之后

      （c）Select关键字之后
```
# 3 多表查询的示例
```
1. 查询员工的姓名、年龄、职位、部门信息(隐式内连接)

Select  e.name, e.age, e.job, d.name From employees As e, dept As d Where e.dept_id = d.id;

2. 查询年龄 < 30的员工的姓名、年龄、职位、部门信息（显示内连接）

Select e.name, e.age, e.job, d.name From employees As e Inner Join dept As d On e.dept_id = d.id Where e.age < 30;

解释： 隐式内连接 （1）多表连接方式：表名1, 表名2  （2）连接条件： 用Where语句
      
       显示内连接 （1）多表连接方式：表名1 Inner Join 表名2，其中Inner可以省略  （2）连接条件：用On语句 限定语句Where接在On语句之后

3. 查询所有年龄 > 40的员工，及其所属的部门名称， 如果员工没有分配部门，也展示出来

Select e.*, d.name From employees As e Left Join dept As d On e.dept_id = d.id Where age > 40;

4. 查询所有员工的工资等级

Select e.name, e.salary, s.grade, s.lowsalary, s.highsalary From employees As e, salgrade As s Where e.salary Between s.lowsalary And s.highsalary;

5. 查询"研发部"所有员工的信息和工资等级
-- 表：employees（员工表）、dept（部门表）、salgrade（薪资等级表） 
-- 连接条件：（1）e.salary Between s.lowsalary And s.highsalary （2）e.dept_id = d.id       ## 连接条件(1) 说明了 emp和salgrade表连接条件 (2) emp和dept表的连接条件
-- 查询条件： dept.name = "研发部"

Select e.*, s.grade From employees e, dept d, salgrade Where e.dept_id = d.id And (e.salary Between s.lowsalary And s.highsalary) And d.name = "研发部";

解释： Where之后 前一个And为两两表之间的连接条件， 最后一个And为查询条件
```