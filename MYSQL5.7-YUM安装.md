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

> MySQL设置简单密码

    vim /etc/my.conf
    validate_password=0         #在my.conf配置文件中添加此参数即可设置简单密码

> 修改MySQL登录密码

    set password for root@localhost=password('gzyc@123');  