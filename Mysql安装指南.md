 一、配置安装yum源

 1. 下载yum源：   wget -c https://repo.mysql.com//mysql80-community-release-el7-3.noarch.rpm
 2. 安装 ： rpm -ivh mysql80-community-release-el7-3.noarch.rpm
 3. 启用5.7 禁用8.0 ： vi /etc/yum.repos.d/mysql-community.repo   enabled=1为启用，enabled=0为禁用
 
 二、安装MySQL

 1. yum install -y mysql-server


