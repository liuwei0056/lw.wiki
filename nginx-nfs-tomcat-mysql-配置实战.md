## 配置简介

> * 1台nginx服务器做负载均衡和动静分离，动态网页转给tomcat服务器处理

> * 2台tomcat服务器配置多实例，每台服务器上面配置4个实例，总共8个tomcat实例

> * 2台MySQL服务器配置主主同步模式

> * 1台NFS服务器，统一存储网站代码文件

***

## 配置环境

> * 一共使用4台虚拟机搭建，1台安装nginx，1台安装nfs，2台分别安装MySQL+tomcat

> * nginx使用源码安装，版本nginx-1.14.2，服务器IP:192.168.3.74

> * tomcat使用源码安装，版本tomcat-8.0.39，使用yum安装jdk，服务器IP：192.168.3.71+192.168.3.72

> * MYSQL使用rpm包安装，版本mysql-community-5.7.24，服务器IP：192.168.3.71+192.168.3.72

> * nfs使用yum安装，服务器IP：192.168.3.73

> * 关闭防火墙和seliunx:systemctl stop firewalld/setenforce 0

> * 192.168.3.71和192.168.3.72上面的tomcat1、2实例使用tomcat网站代码，3、4实例使用jforum网站代码

***

## 两台服务器安装MySQL并配置主主模式

> 第一步，在192.168.3.71上安装MySQL并配置主主模式

    1、上传mysql-community-5.7.24.tar.gz软件包

    2、解压缩：tar zxf mysql-community-5.7.24.tar.gz

    3、安装MySQL： yum localhost -y *rpm

    4、vim /ets/my.comf   写入2个参数：server-id=1 和  log-bin=mysql=-bin 

    5、登录MySQL并创建用户：create user 'tongbu'@'192.168.3.72' identified by '123456';

    6、授权从库连接：grant replication slave on *.* to 'tongbu'@'192.168.3.72' identified by '123456';

    7、执行：show master status;  并记录mysql-bin.000001    |    708 

> 第二步、在192.168.3.72上安装MySQL并配置主主模式

    1、安装MySQL步骤参见上面操作

    2、vim /ets/my.comf   写入2个参数：server-id=2 和  log-bin=mysql=-bin

    3、登录MySQL并执行连接主库命令：
    change master to
    master_host='192.168.3.71',master_user='tongbu',master_password='123456',master_log_file='mysql-bin.000001',master_log_pos=708;

    4、执行开启从库命令：start slave;

    5、执行查看命令：show slave status\G   
    显示如下信息表示配置主从成功
    Slave_IO_Running: Yes                  
    Slave_SQL_Running: Yes

    6、执行授权命令：grant replication slave on *.* to 'tongbu'@'192.168.3.71' identified by '123456';

    7、执行：show master status;  并记录mysql-bin.000001    |    154

    8、在192.168.3.71主库上面登录MySQL并执行：
     change master to
     master_host='192.168.3.72',master_user='tongbu',master_password='123456',master_log_file='mysql-bin.000001',master_log_pos=154;

    9、在192.168.3.71主库上面执行开启从库命令：start slave;

    10、在192.168.3.71主库上面执行查看命令：show slave status\G   
    显示如下信息表示配置主主成功
    Slave_IO_Running: Yes                  
    Slave_SQL_Running: Yes

    11、创建数据库：create database jforum charset=utf8;

    12、授权用户连接：grant all on jforum.* to jforum@'%' identified by '123456';

***

## 安装nfs

> 在192.168.3.73安装nfs

    1、执行安装命令：yum install -y nfs*

    2、创建目录：mkdir /data/nfs并授权

    3、vim /etc/exports  写入参数：/data/nfs 192.168.3.*(rw,sync)

    4、mkdir /data/nfs/tomcat并放入tomcat网站代码文件，mkdir /data/nfs/jforum并访问jforum网站代码文件

***
      
## 两台服务器安装tomcat多实例

> 第一步、分别在两台服务器上安装tomcat和jdk，挂载代码文件目录

    1、上传并解压软件包：tar zxf apache-tomcat-8.0.39.tar.gz
 
    2、复制到指定目录：
    \cp -r  apache-tomcat-8.0.39 /usr/local/tomcat_1
    \cp -r  apache-tomcat-8.0.39 /usr/local/tomcat_2
    \cp -r  apache-tomcat-8.0.39 /usr/local/tomcat_3
    \cp -r  apache-tomcat-8.0.39 /usr/local/tomcat_4

    3、yum安装jdk工具包：yum install -y *jdk

    4、挂载代码目录：mount -t nfs 192.168.3.73:/data/nfs /data/nfs

> 第二步、两台服务器上分别配置4个tomcat实例，修改配置文件
 
    1、编辑：vim /usr/local/tomcat_1/conf/server.xml
       修改发布目录为挂载目录下的/data/nfs/tomcat，插入参数：<Context path="/" docBase="/data/nfs/tomcat" debug="0" reloadable="true" />
       
       编辑：vim /usr/local/tomcat_2/conf/server.xml   端口8005改为8006，8009改为8010，8080改为8081
       修改发布目录为挂载目录下的/data/nfs/tomcat，插入参数：<Context path="/" docBase="/data/nfs/tomcat" debug="0" reloadable="true" />
       
       编辑：vim /usr/local/tomcat_3/conf/server.xml   端口8005改为8007，8009改为8011，8080改为8082
       修改发布目录为挂载目录下的/data/nfs/jforum，插入参数：<Context path="/" docBase="/data/nfs/jforum" debug="0" reloadable="true" />
       
       编辑：vim /usr/local/tomcat_2/conf/server.xml   端口8005改为8008，8009改为8012，8080改为8083
       修改发布目录为挂载目录下的/data/nfs/jforum，插入参数：<Context path="/" docBase="/data/nfs/jforum" debug="0" reloadable="true" />
    
     6、分别启动4个tomcat服务：/usr/local/tomcat_1/bin/startup.sh

***

## 安装nginx并配置负载均衡、动静分离

> 第一步，安装nginx

    1、上传并解压缩：tar zxf nginx-1.14.2.tar.gz

    2、预编译：./configure --prefix=/data/nginx

    3、编译安装：make && make install

> 第二部，修改nginx配置文件，如下所示

    upstream tomcat_web {
        server 192.168.3.71:8080 weight=100 max_fails=2 fail_timeout=15;
        server 192.168.3.71:8081 weight=100 max_fails=2 fail_timeout=15;
        server 192.168.3.72:8080 weight=100 max_fails=2 fail_timeout=15;
        server 192.168.3.72:8081 weight=100 max_fails=2 fail_timeout=15;
    }
    upstream jforum_web {
        server 192.168.3.71:8082 weight=100 max_fails=2 fail_timeout=15;
        server 192.168.3.71:8083 weight=100 max_fails=2 fail_timeout=15;
        server 192.168.3.72:8082 weight=100 max_fails=2 fail_timeout=15;
        server 192.168.3.72:8083 weight=100 max_fails=2 fail_timeout=15;
    }
    server {
        listen       80;
        server_name  v1.jf.com;

        location / {
            proxy_pass http://tomcat_web;
            proxy_set_header Host  $host;
            proxy_set_header X-Real-IP   $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        location ~ \.(htm|html|xml|js|css|jpg|png|jpeg|txt|doc)$ {
            root /data/nfs/tomcat;
            index index.html;
        }
    }

    server {
        listen       80;
        server_name  v2.jf.com;

        location / {
            proxy_pass http://jforum_web;
            proxy_set_header Host  $host;
            proxy_set_header X-Real-IP   $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        location ~ \.(htm|html|xml|js|css|jpg|png|jpeg|txt|doc)$ {
            root /data/nfs/jforum;
            index index.html;
        }

    }

***

> 注意事项：挂载目录权限问题以及防火墙关闭


    

    
