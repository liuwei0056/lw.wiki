## 概述
> * MYSQL是开源的关系型数据库服务器软件，目前由Oracle公司开发和维护
> * centos7里面已经默认不提供MYSQL源，需自行下载repo源仓库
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

    yum install -y mysql-server

> 查看MySQL初始密码

    cat /var/log/mysql.log|grep pass

> 修改MySQL登录密码

    set password for root@localhost=password('gzyc@123');  