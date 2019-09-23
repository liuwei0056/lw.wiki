validate_password=0     #在/etc/my.conf中添加此参数，可以实现设置简单命令
create user 'tongbu'@'192.168.3.72' identified by '123456'           #创建tongbu用户及密码，并授权哪个IP能连接
grant replication slave on *.* to 'tongbu'@'192.168.3.72' identified by '123456';     #授权IP地址主机可以使用tongbu用户连接主库
change master to
master_host='10.0.0.6',master_user='tongbu',master_password='123456',master_log_file='mysql-bin.000002',master_log_pos=398;