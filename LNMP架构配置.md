## LNMP简介
> * LNMP代表的就是：Linux系统下Nginx+MySQL+PHP这种动态网站服务器架构

***

## LNMP配置环境

    1台服务器安装nignx（192.168.3.74）
    2台服务器安装php（192.168.3.73）
    2台服务器做MySQL主从，master（192。168.3.71），slave（192.168.3.72）

***

## LNMP配置步骤详解

 * nginx配置

## LNMP配置不成功示例---php连接未成功
> 示例一
    
    2019/09/30 00:43:44 [error] 7154#0: *4 recv() failed (104: Connection reset by peer) while reading response header 
    from upstream, client: 192.168.3.103, server: www.dz.com, request: "GET /index.php HTTP/1.1", upstream: 
    "fastcgi://192.168.3.73:9000", host: "192.168.3.74"

    #如果访问页面出错，查看error日志出现以上错误信息，分析上述错误代码(104: Connection reset by peer)，提示对方重置连接，解决方法如下：

    vim /etc/php-fpm.d/www.conf

    listen.allowed_clients = 127.0.0.1          #修改此IP为nginx服务器IP，授权nginx连接

> 示例二

    2019/09/30 00:56:08 [error] 7154#0: *22 connect() failed (111: Connection refused) while connecting to upstream, 
    client: 192.168.3.103, server: www.dz.com, request: "GET /index.php HTTP/1.1", upstream: 
    "fastcgi://192.168.3.73:9000", host: "192.168.3.74"

    #1、分析上述错误代码(111: Connection refused)，提升连接拒绝，检查php-fpm服务是否启动
    #2、netstat -natp查看php-fpm服务端口监听是不是0.0.0.0:9000，如果不是请到配置文件修改成0.0.0.0

> 示例三

    2019/09/30 01:03:33 [error] 7154#0: *33 connect() failed (113: No route to host) while connecting to upstream, client: 
    192.168.3.103, server: www.dz.com, request: "GET /index.php HTTP/1.1", upstream: "fastcgi://192.168.3.73:9000", host: 
    "192.168.3.74"

    #分析上述错误代码(113: No route to host)，有可能是端口不通或者防火墙已启用造成的，开放端口或者关闭防火墙解决

> 示例四

    2019/09/30 21:50:30 [error] 7292#0: *215 FastCGI sent in stderr: "Primary script unknown" while reading response 
    header from upstream, client: 192.168.3.103, server: www.dz.com, request: "GET /index.php HTTP/1.1", upstream: 
    "fastcgi://192.168.3.73:9000", host: "www.dz.com"

    #遇到上述错误，请排除文件路径，目录访问用户和权限等，确实没有问题的话请关闭selinux
