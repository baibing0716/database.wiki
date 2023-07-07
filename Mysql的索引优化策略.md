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

```