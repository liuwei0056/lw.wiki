## 概述
> * PHP是一门编程语言，基于PHP语言开发的网页称之为PHP动态网页，nginx不能直接解析动态网页，需要FastCGI模块转发给PHP-CGI来解析动态网页
> * PHP程序是一种管理PHP动态网页的程序，PHP-FPM相当于进程管理器，PHP-CGI相当于解析器，PHP程序负责响应nginx转发过来PHP动态网页请求，并随之与MySQL数据库连接并产生交互
> * PHP源码下载地址：https://www.php.net/downloads.php
> * PHP官网地址：https://www.php.net

***

## PHP源码安装步骤

> * 下载源码包并解压缩进入目录中

    wger -c https://www.php.net/distributions/php-7.2.22.tar.gz
    tar zxf php-7.2.22.tar.gz
    cd php-7.2.22

> * 安装依赖包

    yum -y install gd curl curl-devel libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel libxml2 libxml2-devel mysql-devel

> * 预编译

    ./configure --prefix=/usr/local/php5 --enable-fpm --enable-debug --with-gd --with-jpeg-dir --with-png-dir --with-freetype-dir --enable-mbstring --with-curl 
