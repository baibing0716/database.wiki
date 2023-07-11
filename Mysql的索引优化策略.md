# Mysql的索引优化
```
1. Insert优化

2. Primary Key优化

3. Order By优化

4. Group By优化

5. Limit优化

6. count优化

7. Update优化
```
## 1. Insert优化
```
(1) 批量插入 :  不要每次一条、一条的插入数据建议批量插入数据（1条Insert语句批量插入记录项最好不要超过1000条记录项，超过1000条记录，则分开n条Insert语句）

                Insert Into employess Values('Tom', 202201012),('John', 202201013),('Susan', 202201014);

(2) 建议手动控制事务插入
                start transaction;

                Insert Into employess Values('Tom', 202201012),('John', 202201013),('Susan', 202201014);

                Insert Into employess Values('Vivi', 202201015),('Jack', 202201017),('Uzi', 202201016);

                Insert Into employess Values('Tiger', 202201018),('Crisp', 202201019),('Meiko', 202201020);

                commit;

(3) 主键插入的时候按顺序插入或者采用自增的方式


(4) 大批量插入数据方式 load指令

     （a） 连接Mysql服务器的客户端的时候 mysql --local-infile -u -root                    # 连接的时候指定--local-infile选项

     （b） 查看系统变量是否开启load指令, 未开启则设置

           Select @@local_infile;                                                        # 查询系统变量 0 表示关闭 1 表示启用

           Set Global local_infile = 1; 

           Select @@local_infile;
  
      （c） 选择要插入数据的DB，创建或使用与要导入文件格式相同的表结构
 

      （d） Load Data Local File '目录/要导入文件' Into Table '表名' Fields Terminated By ',' Lines Terminated By '\n';      # 100W的数据插入不到20s

要导入的文件格式如下：（字段与字段之间用','分割, 记录项与记录项之间用'\n'进行换行）
1, jdTmadnashd, jdTmaashdio, jdTmasadhao, 2022-10-09
2, jdTnadnashd, jdTnaashdio, jdTnasadhao, 2022-10-10
......
```
## 2. Primary Key优化
```
在InnoDB存储引擎中，表中Data依据是Primary Key的顺序组织存放，这种存储方式的表称为索引组织表(IOT Index Organized Table).

InnoDB存储结构逻辑：表空间（Table space）--->段（Segment）----->区（Extent）----->页（Page）----->行（Row）

区大小默认 1M

页是DBMS磁盘管理的最小单元：默认16K （主键顺序插入），可以通过参数

页分裂：

页合并：

主键设计原则： 1）尽量降低主键的长度 
              2）尽量使主键顺序插入，使用Auto_Increment自增主键
              3）尽量不要使用UUID作为主键，因为没有规律，比如身份证号等
              4）业务操作，尽量避免对主键修改
```
![InnoDB逻辑存储结构](https://img-blog.csdnimg.cn/2745766058ad4db9a83602e1ffb43c07.png)
## 3. order By优化
```
```