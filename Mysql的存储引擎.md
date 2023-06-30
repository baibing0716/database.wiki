# 一、Mysql的存储引擎
## 1.1 Mysql的体系结构----索引是位于存储引擎层，不同存储引擎，索引数据结构不同，索引最终存于磁盘上
```
网络连接层： 提供TCP的外部连接

服务层： 缓存、连接池等是位于当前层

存储引擎层：（1）基于Table，而非基于DB；（2）Mysql的默认存储引擎Innodb；（3） 可插拔式存储引擎、也可定制化存储引擎

系统文件层：各种Log、数据文件、配置文件、PID文件、Socket文件
```
![Mysql的体系结构图](https://img-blog.csdnimg.cn/20210303232240506.png)
## 1.2 Mysql的存储引擎简介
```
Show Engines;            # 查看Mysql所支持的存储引擎

Create Table Test (
   int id,
   name varchar(10)
)Engine = Memory;
```

## 1.3 Mysql存储引擎特点

## 1.4 存储引擎该如何选择

# 二、Innodb存储引擎