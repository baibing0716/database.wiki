> 函数概念：是Mysql内置的一段可以直接被另一段程序直接调用的程序或代码
> Mysql的函数分类： （1）字符串函数 （2）数值函数 (3) 日期函数 （4）流程函数
# 1. 字符串函数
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
# 2. 数值函数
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
# 3. 日期函数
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

# 4. 流程控制函数
```
If(Val, t, f)                      # 如果Value为true，则返回t，否则返回f

IfNull(Val1, Val2)                 # 如果Val1不为空，则返回Val1，否则返回Val2

Case When [val]                    # 如果val1为true，返回res1, 否则返回default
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
```