## 概述
> * redis是开源的、高性能的、内存存储方式、典型的非关系型数据库，具有缓存加速功能，高可用、支持分布式集群
> * redis数据持久化到硬盘默认是存储在/var/lib/redis/dump.rdb文件中
> * ContOS 7中CentOS-Base.repo官方源默认已经没有redis源，需要安装扩展源epel.repo来安装redis
> * redis官网：https://redis.io     中文网：http://www.redis.cn
> * php连接redis服务器需要安装php-redis扩展驱动，也就是在php机器上执行安装命令：yum install -y php-redis
> * redis可以配置主从同步，一主多从，主从级联，但是不支持主主同步

***

## redis使用yum安装方式

> 1、由于centos7的官方源里面没有redis，所以需要先安装扩展源

    yum install -y epel-release

> 2、yum安装

    yum install -y redis*

> 查看redis相关配置文件目录

    rpm -ql redis

***

## redis 主从配置方法

> 修改2台redis配置文件bind参数
    
    bind 0.0.0.0 6379                    #监听所有网段端口，允许所有网段主机连接

> slave从库的配置文件中增加参数
    
    slaveof 主库IP 6379                  #设置连接主库

> 查看日志，主从同步是否连接成功

    tail -f /var/log/redis/redis.log

***

## redis主从互换

> 当redis主库宕机后，需手动在php文件中切换到redis从库上面使用，然后修改从库配置文件如下
    
    bind 0.0.0.0 6379    

    slaveof 192.168.3.74 6379            #此从库参数注释掉，从库改成主库
    
    slave-read-only no                   #从库只读，不能写入，修改为no代表可写

> redis主从对换

    1、从库上注释：slaveof 主库ip 6379  此机变主库
   
    2、主库上添加：slaveof 主库ip 6379  此机变从库

    #主从对换完成

***
   
