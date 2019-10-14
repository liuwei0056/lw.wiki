## 概述
> * MYSQL是开源的、硬盘存储、支持事务型、典型的关系型数据库（RDBMS）软件，已经被Oracle公司收购
> * CentOS7里面已经默认不提供MYSQL源，需自行下载repo源仓库
> * CentOS7里面默认是MariaDB源，MariaDB是MySQL被Oracle公司收购之后，由原开发团队开发的，命令和MySQL命令基本一致
> * 下载站点：http://dev.mysql.com/downloads/mysql/
> * 官方文档：http://dev.mysql.com/doc/refman/5.7/en/
> * MYSQL教程：https://wizardforcel.gitbooks.io/w3school-sql
> * repo仓库：http://repo.mysql.com/mysql-community-release-el7.rpm
> * 连接驱动：https://www.mysql.com/products/connector/


## Yum安装步骤
> 下载MySQL源仓库
    
    wget -c http://repo.mysql.com/mysql-community-release-el7.rpm

> 修改mysql-community.repo文件，启用5.7 禁用8.0  enabled=1为启用，enabled=0为禁用

    vim /etc/yum.repos.d/mysql-community.repo

> 安装MySQL

    yum install -y mysql-server           #安装MySQL
    yum install -y mariadb-server         #安装MariaDB

> 查看MySQL初始密码

    cat /var/log/mysql.log|grep pass

 ***

## MySQL常用命令

> MySQL忘记登录密码

    vim /etc/my.conf
    skip-grant-tables          #在my.conf配置文件中添加此参数即可免密登录

    #免密登录MySQL后刷新用户权限
    flush privileges;
  
    #然后修改用户密码之后在注释掉上述免密参数重启服务即可
    set password for root@localhost=password('123456');

> MySQL设置简单密码

    vim /etc/my.conf
    
    validate_password=0         #在my.conf配置文件中添加此参数即可设置简单密码

> 修改MySQL登录密码

    set password for root@localhost=password('123456'); 

> 创建MySQL数据库
 
    create database test charset=utf8;              #创建数据库
    
    drop database jfedu;                            #删除数据库

> 创建MySQL用户

    create user test identified by '123456';                  #创建test用户，test后面不加@ip地址，默认就是%代表所有用户都可以连接

    drop user 用户名@iP地址;                                   #删除用户

    rename user root@'localhost' to root@'%';                 #修改用户

    grant all on *.* to root@% identified by '123456';        #授权用户

    revoke all on *.* from test@192.168.3.73;                 #取消授权

    select user,host from mysql.user;                         #查询所有用户

    show grants for test@192.168.3.73;                        #查询用户权限

> MySQL刷新权限，使之立即生效

    flush privileges;  
    