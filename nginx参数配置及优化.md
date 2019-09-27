## 概述
> * 本节内容主要是讲解nginx主配置文件nginx.conf里面的参数含义及优化

***

## nginx参数解析

> 全局参数

    user www www；           #运行nginx的用户名和用户组
   
    worker_processes 1；     #工作进程数量，一般默认为1就可以，如需优化设置，最好设置和cpu内核数量一样，也可设置为自动auto

    worker_cpu_affinity 0001 0010 0100 1000；       #此参数为每个worker进程设置使用哪个CPU内核，默认配置没有此参数

    worker_rlimit_nofile 65535；    #此参数含义为：worker进程最大打开系统文件数。这是除了ulimit之外的一种设置可用的描述符的方式，该指令与使用ulimit对用户的设置是同样的效果。此指令的值将覆盖ulimit的值。此参数一般设置为大于worker_processes * worker_connections的值

> events模块参数

    use epoll；                    #此参数为处理网络消息的I/O事件驱动器模型，epoll这种方式是在Linux 2.6以上内核中是最高效的方式

    accept_mutex on;               #设置网网络连接序列化，防止惊群现象发生（当某一时刻只有一个网络连接请求时，多个睡眠的进程被同时叫醒，这样会损耗系统性能。此参数作用就是对多个worker进程接收连接时进行序列化，防止多个进程争抢资源。）

    multi_accept on;               #设置单个worker进程可以同时接受多个网络连接（默认为一个工作进程只能一次接受一个新的网络连接，设置为on后可以同时接受多个网络连接）
    
    worker_connections 20480;       #定义每个worker进程同时开启的最大并发连接数，即允许每个进程最多只能有这么多连接，最好让worker_processes*worker_connections/4小于系统进程打开的文件总数

    