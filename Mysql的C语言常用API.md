# 一、通过程序实现了Mysql数据库的步骤
## 1.1 C语言实现Mysql连接的步骤
```
1. 初始化连接环境

2. 连接Mysql的数据库

        服务器IP
 
        服务器Port

        服务器Username

        服务器Password

        需要操作DB名称

3. 对DB的操作
     1） 简单对DB进行操作

     2） 如果对DB要进行事务的操作，进行数据的增加、删除、更新，需要对事务的结果进行判断，成功：commit; 失败：roolback;

4. 对DB操作后res进行结果集进行遍历、处理得到自己想要的res

5. 释放资源
```

## 1.2 C语言中对常用的数据结构的定义
```
MYSQL handler;                              # MYSQL是一个句柄类型(mysql_init的时候会申请内存，该句柄具有唯一性不能复制)

MYSQL_RES* res;                             # MYSQL_RES代表是查询的结果集(mysql_store_result、mysql_use_result的时候会申请内存)

MYSQL_ROW row;                              # MYSQL_ROW代表是将MYSQL_RES的结果集转换成一行行的行记录的数据集（仅仅是结构类型的数组） 

MYSQL_FIELD* fields;                        # MYSQL_FIELD代表是将MYSQL_RES的结果集转换成一列列的列记录的数据集（仅仅是结构类型的数组） 

MYSQL_FIELD_OFFSET                          # 这是 MySQL 字段列表中偏移量 使用 [mysql_field_seek()]偏移量是行内的字段编号，从零开始
```

## 1.3 C语言API针对以上的步骤
```
1. 初始化连接环境
/*
   作用：分配内存、初始化MYSQL对象
   
   参数: 传一个自定义的MYSQL handler地址，对象将被初始化并返回该对象的地址
     
         传NULL，函数分配内存、初始化并返回一个MYSQL的新对象（由Mysql服务生成一般不这样用）
     
   返回值：成功 返回Mysql对象的地址
           失败  返回NULL （内存不足）

注意点：该函数在多线程的环境下是不安全的
*/
MYSQL* mysql_init(MYSQL* handler);


2. 连接Mysql服务
/*
    作用：尝试与Mysql服务器建立连接，并返回与MYSQL服务连接的句柄

    参数：在如下已有解释

    返回值： 成功 返回Mysql连接的handler的地址 
             失败 返回NULL

注意：mysql_real_connect函数是一个同步函数，异步函数对应的是mysql_real_connect_noblocking
*/
MYSQL* mysql_real_connect(
     MYSQL* handler,                        # mysql_init的返回值
     const char* host,                      # 连接主机IP, 如果该值为NULL或localhost的话，表示连接的是本地主机
     const char* username,                  # 连接到主机的用户名，默认root
     const char* password,                  # 连接到主机的密码
     const char* db,                        # 要使用的DB的名称
     unsigned int port,                     # 连接到Mysql服务的端口号, 若为0,表示采用的Mysql默认端口3306; 若！= 0表示使用该值作为端口
     const char* unixsock,                  # 是否采用Unix本地套接字连接，通常设为NULL
     unsigned long cltflag                  # 通常指定为0
)
5. 释放资源
   (I) 释放结果集
       /*
           作用：释放结果集的内存，结果集内存申请的函数：mysql_store_result()、mysql_use_result()、mysql_list_db()等

           参数：用户自定义的MYSQL_RES* res的空指针

           返回值：无
       */
       void mysql_free_result(MYSQL_RES* res);              # 入参指的是MYSQL_RES* res;

   (II) 释放Mysql服务的连接句柄
       /*
           作用：关闭一个之前打开的句柄，句柄内存申请的函数: mysql_init()函数
            
           参数：之前mysql_init时传入的参数

           返回值：无
       */
       void mysql_close(MYSQL* handler);               # 入参指的是MYSQL handler;
```
# 二、 核心步骤处理
## 2.1 SQL语句执行
```
-------------------------------------------SQL语句执行返回结果集-----------------------------------------------
/*
    作用：执行用户自定义的SQL语句
         SQL为单语句的话字符串结尾不能有“;”或“\G”, 默认的SQL语句终止符'\0'
         SQL为多语句的话，则多个命令之间用“;”进行分割，最后一条语句结尾仍不需要加“;”

    参数： handler 数据库的句柄

           sql  用户自己拼装的SQL语句        

    返回值：成功 0   失败 非0的值，具体查看错误码(官方手册)

注意：mysql_query函数不能够获取二进制的数据，因为二进制数据可能包含'\0'    
*/
int mysql_query(MYSQL* handler, const char* sql);

/*
    作用：执行用户自定义的SQL语句
         SQL为单语句的话字符串结尾不能有“;”或“\G”;
         SQL为多语句的话，则多个命令之间用“;”进行分割，最后一条语句结尾仍不需要加“;”

    参数： handler 数据库的句柄

           sql  用户自己拼装的SQL语句

           length sql语句的长度

    返回值：成功 0   失败 非0的值，具体查看错误码 

注意：(1) mysql_real_query函数能够获取二进制的数据，二进制数据可能包含'\0'【也就是说mysql_real_query不会因为sql语句中'\0'为中断符】 

      (2) mysql_real_query效率会高比mysql_query【因为不需要通过strlen求传入sql语句的长度】
*/
int mysql_real_query(MYSQL* handler, const char* sql, unsigned length);

----------------------------------SQL语句检查执行返回结果集是否正确------------------------------------------

一般情况下检查获取的结果集是否正确采用如下的函数
/*
    作用：返回该连接上查询的列数
    参数：连接handler
    返回值：成功 查询结果集的列数(MYSQL_RES* res列数)  0 表示未查询到数据
*/
unsigned int mysql_field_count(MYSQL* handler);


示例：
if (mysql_query(&mysql,query_string))
{
   // mysql_query调用失败
} else {                                            // mysql_query调用成功的话
    result = mysql_store_result(&mysql);
    if (result) {                                   // 有多少行
        num_fields = mysql_num_fields(result);      // 检索行数，最后需要调用mysql_free_result(result)
    } else {                                        // mysql_store_result函数什么都没返回的情况下
        if(mysql_field_count(&mysql) == 0) {        // 查询是Select语句
            num_rows = mysql_affected_rows(&mysql); // 还是DML语句
        } else {
            fprintf(stderr, "Error: %s\n", mysql_error(&mysql)); // 执行失败
        }
    }
}
```
## 2.2 行数据集结果处理
```
MYSQL_ROW mysql_fetch_row(MYSQL_RES* res);                                               # 获取行 再遍历每一列

uint64_t mysql_num_rows(MYSQL_RES *res);                                                 # 表中有多少行
```
## 2.3 列数据集结果处理
```
（1）获取表中的列数      unsigned int mysql_num_fields(MYSQL_RES* res);                   # 表中有多少列

（2）获取每一列的字段长度 unsigned long* mysql_fectch_lengths(MYSQL_RES* res);            # 返回unsigned long数组

（3）获取每一列的字段名称 MYSQL_FIELD* mysql_fetch_fields(MYSQL_RES* res);                # 返回值结构体数组

（4）返回最近查询的列数 unsigned int mysql_field_count(MYSQL* handler);                   # 此函数一般用来判断mysql_store_result函数结果集是否产生了非空结果
```
## 2.4 事务处理
```
（1） 设置事务是否为自动提交 mysql_autocommit(MYSQL* handler, int mode);                   #  1 自动提交 0 手动提交

（2） 提交事务              mysql_commit(MYSQL* handler);                                

（3） 回滚事务              mysql_roolback(MYSQL* handler); 
```

## 2.5 通常的编程框架
```
MYSQL handler;
MYSQL_RES* res;
MYSQL_ROW  row;
MYSQL_FIELD* fields;
// (1) 组装SQL语句 如snprintf、stringstream等方式

// (2) mysql_query(&handler, sql);

// (3) res = mysql_store_result(&handler);

unsigned int columns = mysql_num_fields(res);   // 获取有多少列
fields = mysql_fetch_fields(res);               // 获取到每一列
while (row = mysql_fetch_row(res)) {            // 获取到所有行
    unsigned long* lens = nullptr;
    lens = mysql_fectch_lengths(res);
    for (const auto& num : columns) {
        printf("列名【%s】", fields[num].name,  )
    }
}
```