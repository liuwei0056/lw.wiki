## 概述
> * nginx是一款高性能的web服务器，占用内存少，可以发布静态网页，具有高并发特性，理论支持50000个并发响应
> * nginx支持的主要功能有：负载均衡、反向代理、动静分离、读写分离等
> * nginx源码包下载地址：http://nginx.org/en/download.html
> * nginx技术文档：http://nginx.org/en/

***

## nginx工作原理
    
> nginx模块，从结构上分为基础模块、核心模块、第三方模块

    1、基础模块
    HTTP server模块：此模块为虚拟主机模块，每个虚拟主机就代表一个网站
    HTTP access模块：此模块用于虚拟主机访问，起到记录用户访问日志功能
    HTTP FastCGI模块：此模块是用于处理动态网页，用于和后端PHP程序进行交互，负责把用户访问nginx上的PHP请求（即动态网页请求）转发给后端的PHP程序来处理
    HTTP proxy模块：此模块为反向代理功能模块，负责配置后端转发参数

    2、核心模块
    HTTP模块：用于发布web服务网站的模块
    event模块：用于处理nginx上面的各种访问请求，并进行响应
    mail模块：用于邮箱代理功能

    3、第三方模块
    HTTP Upstream Request Hash模块:利用hash 算法进行负载均衡的模块。
    HTTP Access Key模块：http 请求访问校验模块
    Limit_req模块： http 请求限制模块
    Upstream check module模块：检测后端负载转发的模块。

***

## nginx源码安装配置文件详解
    
    # nginx中默认目录详解
    conf: 存放nginx 配置文件
    html：存放nginx发布网页
    logs：存放nginx 日志文件
    sbin：存放nginx 启动文件

    yum安装方式的默认配置文件：/etc/nginx/nginx.conf
    源码安装方式的默认配置文件：/usr/local/nginx/conf/nginx.conf
    yum安装方式的默认发布目录：/usr/share/nginx/html/
    源码安装方式的默认发布目录：/usr/local/nginx/html/

    nginx 访问日志文件:/usr/local/nginx/logs/access.log
    nginx 错误日志文件:/usr/local/nginx/logs/error.log
    nginx 启动文件:/usr/local/nginx/sbin/nginx

***

## location规则匹配详解

> location 规则匹配分为普通字符匹配，正则表达式匹配
    
    Location =   location ^~  location /  三种都属于普通字符串匹配
    Location ~   location ~*  location !~  location !~* 则属于正则表达式匹配。

    =           精确匹配
    ^~          最大前缀匹配
    /           最大前缀匹配，匹配/，通用匹配，任何请求都会匹配到
    ~           区分大小写的正则匹配
    ~*          不区分大小写正则匹配
    !~          区分大小写不匹配
    !~*         不区分大小写不匹配 

***

## location规则匹配示例


## 源码安装步骤详解

> 下载源码包并解压缩进入目录中


    wget -c http://nginx.org/download/nginx-1.14.0.tar.gz 
    tar zxf nginx-1.14.0.tar.gz
    cd nginx-1.14.0

> 安装预编译环境，依赖包

    yum install -y gcc gcc-c++ make automake autoconf libtool pcre* zlib openssl openssl-devel

> 如需隐藏nginx版本信息，则在nginx目录中运行以下命令

    sed -i -e 's/1.14.0//g' -e 's/nginx\//JWS/g' -e 's/"NGINX"/"JWS"/g' src/core/nginx.h

> 创建nginx用户

    useradd -r -s /sbin/nologin www

> 预编译

    ./configure --prefix=/usr/local/nginx --user=www --group=www --with-http_stub_status_module --with-http_ssl_module

> 编译并安装

    make && make install 

> 检查nginx是否安装正确

    /usr/local/nginx/sbin/nginx -t

> 设置软链接

    ln -s /usr/local/nginx/sbin/nginx /usr/bin/

> 启动nginx

    nginx                      #启动nginx
    nignx -s reload            #重启nginx服务
    nginx -V                   #查看nginx版本
    
   
    
    