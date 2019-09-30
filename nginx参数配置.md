## 概述
> * nginx是一款轻量级web服务器、反向代理服务器，占用内存少，启动快，高并发能力强，在互联网中广泛应用
> * 本节内容主要是讲解nginx主配置文件nginx.conf里面的参数含义及优化
> * nginx主要功能：正向代理和反向代理、负载均衡、动静分离、读写分离

***

## nginx功能解析
> 正向代理和反向代理

    正向代理：针对客户端而言，代理服务器代理客户端请求，转发客户段请求给服务器，并将从服务器获得的内容返回给客户端。正向代理是代理客户端

    反向代理：针对客户端而言，代理服务器就是客户端需要访问的原始服务器，代理集群的web节点服务器并返回结果给客户端。反向代理是代理服务器
    
 
> 负载均衡

    负载均衡也是Nginx常用的一个功能，负载均衡的意思就是分摊到多个服务器上进行执行。负载均衡配置一般都需要同时配置反向代理，通过反向代理跳转到负载均衡的多个服务器上面执行相关任务。
    
    负载均衡RR轮询策略：每个请求按时间顺序逐一分配到不同的后端服务器，如果后端服务器down掉，能自动剔除。可通过指定weight权重来设置轮询几率，后台服务器性能相同的情况下权重可设置一样使访问几率相同，后台服务器性能不一致的情况下可调整权重指定性能好的服务器访问几率大。
    负载均衡ip_hash策略：某些情况下，我们需指定同一个IP地址的客户访问同一台服务器的时候就可通过ip_hash均衡策略实现。

> 读写分离

    nginx可通过中间件mysql-proxy连接mysql主从来达到读写分离的功能，master库写入数据、主从同步数据到slave，slave库读取，读写分离实现

***

## nginx进程原理
> nginx启动后会生成一个master进程
    
     master进程主要用来管理worker进程，包含：接收来自外界的信号，向各worker进程发送信号，监控worker进程的运行状态，当worker进程退出后(异常情况下)，会自动重新启动新的worker进程。master进程充当整个进程组与用户的交互接口，同时对worker进程进行监护。它不需要处理网络事件，不负责业务的执行，只会通过管理worker进程来实现重启服务、平滑升级、更换日志文件、配置文件实时生效等功能。

> nginx启动后会生成一个或者多个worker进程

    worker进程可以是一个也可以是多个，worker进程的个数是可以设置的，一般我们会设置与机器cpu核数一致。多个worker进程之间是对等的，他们同等竞争来自客户端的请求，各进程互相之间是独立的。
    
    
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

> http模块参数

    server_tokens off;              #此参数可以隐藏nginx版本，但是不能隐藏名称

    upstream www {              
        server 10.0.0.7:80 weight=1 max_fails=2 fail_timeout=10;
        server 10.0.0.8:80 weight=1 max_fails=2 fail_timeout=10;
        server 10.0.0.9:80 weight=1 backup;
        ip_hash;
    }
    #此参数配置负载均衡，一般和反向代理结合使用，起到负载均衡功能

> server模块参数

    proxy_pass http://www.baidu.com;                 #配置反向代理参数，起到转发功能，例如转发到百度网站
    proxy_set_header Host  $host;                    #重写请求头中的host字段（如果后端服务器设置有类似防盗链或者根据http请求头中的host字段来进行路由或判断功能的话，如果反向代理层的nginx不重写请求头中的host字段，将会导致请求失败）
    proxy_set_header X-Real-IP   $remote_addr;       #远端IP，指上一个请求端IP
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;       #多重代理中每个请求端真实IP地址（没有此配置的话后端真实服务器在处理时会认为所有的请求都来在反向代理服务器，如果后端有防攻击策略的话，就会被封掉）


***

## nginx.conf配置文件参考

    
    user  www www;                                    #定义用户名和用户组
    worker_processes  2;                              #开启woeker工作进程数量
    worker_rlimit_nofile 65535;                       #系统最大打开文件数量

    #error_log  logs/error.log;                       #全局error日志
    #error_log  logs/error.log  notice;
    #error_log  logs/error.log  info;

    pid        logs/nginx.pid;                        
    events {
    use epoll;                                        
    accept_mutex on;
    multi_accept on;
    worker_connections  20480;                        #每个worker进程最大并发连接数
    }


    http {
    include       mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '         #定义全局访问日志格式main
                     '$status $body_bytes_sent "$http_referer" '
                     '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  logs/access.log  main;                                                #全局访问日志，调用前面的格式main

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;                         #客户端连接服务器的超时时间，一般默认就行

    #gzip  on;
    server_tokens off;
    server {
        listen       80;
        server_name  localhost;

        #charset koi8-r;

        access_log  logs/host.access.log  main;           #定义server段访问日志，当前虚拟主机的访问日志写入此日志内

        location  / {
              root  html;
            index index.html index.htm;

        }
        error_page  404              /404.html;            #404错误页面

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;           #错误页面
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        location ~ \.php$ {                           #定义php后缀的动态网页路径
           root           /data/php;
           fastcgi_pass   192.168.3.73:9000;
           fastcgi_index  index.php;
           fastcgi_param  SCRIPT_FILENAME     $document_root$fastcgi_script_name;
           include        fastcgi_params;
        }

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
        }
        error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        location ~ \.php$ {
           root           /data/php;
           fastcgi_pass   192.168.3.73:9000;
           fastcgi_index  index.php;
           fastcgi_param  SCRIPT_FILENAME     $document_root$fastcgi_script_name;
           include        fastcgi_params;
        }

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }
