一、通过程序实现了Mysql数据库的步骤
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
MYSQL handler;                              # MYSQL是一个句柄类型(mysql_init的时候会申请内存)

MYSQL_RES* res;                             # MYSQL_RES代表是查询的结果集(mysql_store_result、mysql_use_result的时候会申请内存)

MYSQL_ROW row;                              # MYSQL_ROW代表是将MYSQL_RES的结果集转换成一行行的行记录的数据集（仅仅是结构类型的数组） 

MYSQL_FIELD* fields;                        # MYSQL_FIELD代表是将MYSQL_RES的结果集转换成一列列的列记录的数据集（仅仅是结构类型的数组） 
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
           作用：关闭一个之前打开的句柄，句柄内存申请的函数: mysql_init()、mysql_connect()函数
            
           参数：之前mysql_init时传入的参数

           返回值：无
       */
       void mysql_close(MYSQL* handler);               # 入参指的是MYSQL handler;
```
