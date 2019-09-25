## 概述
> * MYSQL是开源的、硬盘存储、支持事务型、典型的关系型数据库（RDBMS）软件，已经被Oracle公司收购
> * CentOS7里面已经默认不提供MYSQL源，需自行下载repo源仓库
> * CentOS7里面默认是MariaDB源，MariaDB是MySQL被Oracle公司收购之后，由原开发团队开发的，命令和MySQL命令基本一致
> * 下载站点：http://dev.mysql.com/downloads/mysql/
> * 官方文档：http://dev.mysql.com/doc/refman/5.7/en/
> * MYSQL教程：https://wizardforcel.gitbooks.io/w3school-sql
> * repo仓库：http://repo.mysql.com/mysql-community-release-el7.rpm
> * 连接驱动：https://www.mysql.com/products/connector/

*** 
## 1、安装依赖包

    yum -y install gcc-c++ ncurses-devel cmake make perl gcc autoconf automake zlib libxml libgcrypt libtool bison

## 2、下载boost软件包并放置在指定目录     # 没有Boost库无法预编译

    wget http://nchc.dl.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.tar.gz 
    tar zxvf  boost_1_59_0.tar.gz
    mv boost_1_59_0 /usr/local/boost

***
## 3、上传5.7源码安装包并解压缩进入安装目录

    tar -xzf  mysql-5.7.21.tar.gz
    cd  mysql-5.7.21

***
## 4、预编译
    cmake . -DCMAKE_INSTALL_PREFIX=/usr/local/mysql5 \
    -DMYSQL_UNIX_ADDR=/tmp/mysql.sock \
    -DMYSQL_DATADIR=/data/mysql \
    -DSYSCONFDIR=/etc \
    -DMYSQL_USER=mysql \
    -DMYSQL_TCP_PORT=3306 \
    -DWITH_XTRADB_STORAGE_ENGINE=1 \
    -DWITH_INNOBASE_STORAGE_ENGINE=1 \
    -DWITH_PARTITION_STORAGE_ENGINE=1 \
    -DWITH_BLACKHOLE_STORAGE_ENGINE=1 \
    -DWITH_MYISAM_STORAGE_ENGINE=1 \
    -DWITH_READLINE=1 \
    -DENABLED_LOCAL_INFILE=1 \
    -DWITH_EXTRA_CHARSETS=1 \
    -DDEFAULT_CHARSET=utf8 \
    -DDEFAULT_COLLATION=utf8_general_ci \
    -DEXTRA_CHARSETS=all \
    -DWITH_BIG_TABLES=1 \
    -DWITH_DEBUG=0 \
    -DENABLE_DTRACE=0 \
    -DDOWNLOAD_BOOST=1 \
    -DWITH_BOOST=/usr/local/boost


    如果Cmake失败,就：
    rm -rf CMakeCache.txt

*** 
## 5、编译和安装

    make  && make install

***
## 6、创建mysql用户及相关目录并更改用户权限

    mkdir -p /data/mysql  
    chown mysql.mysql -R /usr/local/mysql5 /data/mysql

***
## 7、手动修改MySQL默认配置文件my.conf （删除配置文件内容，添加如下内容）  

    vim /etc/my.conf

    # These are commonly set, remove the # and set as required.
    basedir = /usr/local/mysql5
    datadir = /data/mysql
    port = 3306
    # server_id = .....
    socket = /tmp/mysql.sock
    sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES

    或者

    \cp -f support-files/my-large.cnf /etc/my.cnf         #5.5
    \cp -f support-files/my-default-cnf /etc/my.cnf       #5.7

***
## 8、初始化MySQL

    /usr/local/mysql5/bin/mysqld --initialize --user=mysql --datadir=/data/mysql  --basedir=/usr/local/mysql5

***
## 9、把MySQL加到系统服务并设置开机启动

    ln -s /usr/local/mysql5/bin/* /usr/bin/         #创建软连接
    \cp /usr/local/mysql5/support-files/mysql.server /etc/init.d/mysqld       #设置开机启动，复制MySQL启动文件到开机启动目录下
    chmod +x /etc/init.d/mysqld              #添加执行权限
    chkconfig --add mysqld                   #添加到系统服务
    chkconfig --level 3 mysqld on            #设置运行级别3为开机启动
    systemctl start mysqld                   

***
## MySQL忘记密码怎么登陆

    在my.conf配置文件里面添加参数：skip-grant-tables
    然后重启MySQL服务就可以免密登录MySQL了

    mysql -uroot           #免密登录MySQL
    flush privileges;      #刷新用户权限密码，立即生效
    set password for root@localhost=password('gzyc@123');             #设置MySQL登录密码为gzyc@123

***
设置密码成功之后退出，删除配置文件里面刚才添加的免密登录参数，然后重启MySQL服务就可以使用新设置的密码登录了

