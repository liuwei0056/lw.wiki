## 概述
> * PHP是一门编程语言，基于PHP语言开发的网页称之为PHP动态网页，nginx不能直接解析动态网页，需要FastCGI模块转发给PHP-CGI来解析动态网页
> * PHP程序是一种管理PHP动态网页的程序，PHP-FPM相当于进程管理器，PHP-CGI相当于解析器，PHP程序负责响应nginx转发过来PHP动态网页请求，并随之与MySQL数据库连接并产生交互
> * PHP源码下载地址：https://www.php.net/downloads.php
> * PHP官网地址：https://www.php.net

***

## PHP源码安装步骤(以安装PHP5.6.9为例）

> * 下载源码包并解压缩进入目录中

    wget http://museum.php.net/php5/php-5.6.9.tar.gz
    tar zxf php-5.6.9.tar.gz
    cd php-5.6.9

> * 安装依赖包

    yum -y install gd curl curl-devel libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel libxml2 libxml2-devel mysql-devel php-mysql

> * 预编译

     ./configure --prefix=/usr/local/php5  --enable-fpm --enable-debug --with-gd --with-jpeg-dir --with-png-dir --with-freetype-dir --enable-mbstring --with-curl --enable-mysqlnd --with-mysqli=mysqlnd --with-pdo-mysql=mysqlnd --disable-fileinfo

> * 编译并安装

    make && make install

> * 启动PHP-FPM
    
    \cp php.ini-development /usr/local/php5/lib/php.ini                                     #复制php配置文件
    \cp /usr/local/php5/etc/php-fpm.conf.default /usr/local/php5/etc/php-fpm.conf           #修改php-fpm默认配置文件名称
    \cp /root/php-5.6.9/sapi/fpm/init.d.php.fpm /etc/init.d/php.fpm                         #从解压缩目录下拷贝写好的启动文件到启动目录
    chkconfig --add php-fpm                     #添加系统服务
    chkconfig php-fpm on                        #设置开机启动

    vim /usr/local/php5/etc/php-fpm.conf
    注释掉25行 pid = run/php-fpm.pid 前面的;
    第148、149行修改为：
    user = www
    group = www