## 概述
> * redis是开源的、高性能的、内存存储方式、典型的非关系型数据库，具有缓存加速功能，支持分布式集群、主从同步及高可用
> * ContOS 7中CentOS-Base.repo官方源默认已经没有redis源，需要安装扩展源epel.repo来安装redis
> * redis官网：https://redis.io     中文网：http://www.redis.cn
> * php连接redis服务器需要安装php-redis扩展驱动，也就是在php机器上执行安装命令：yum install -y php-redis

***

## redis yum安装方式

> 1、由于centos7的官方源里面没有redis，所以需要先安装扩展源

    yum install -y epel-release

> 2、yum安装

    yum install -y redis*

> 查看redis相关配置文件目录

    rpm -ql redis

***

## redis 源码安装方式，以安装2.8.13版本为例

> 下载源码包并解压缩接入目录中

    wget http://download.redis.io/releases/redis-2.8.13.tar.gz
    tar zxf redis-2.8.13
    make PREFIX=/usr/local/redis install             #由于makefile文件已经写好，我们只需要直接在源码目录执行make命令进行编译即可
