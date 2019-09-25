## 概述
> * MySQL主从是什么：当主数据库master发生变化的时候，变化会实时同步到从数据库slave上面
> * MySQL主从有什么用处：可以水平拓展数据库的负载能力，高可用，容错，失败切换，数据备份
> * MySQL主从原理：在master机器上，master库发生事务变化时该事务变化会按照顺序写入到bin-log事务日志文件中，slave机器就会读取bin-log日志文件，并根据日志文件中的事务变化，在slave库中进行相应的更改
> * MySQL master原理：主从同步开启后，master机器上会创建bin-log dump线程，当master数据发生改变时，该事件变化按照顺序写入到bin-log日志文件中，当bin-log日志文件发生变化时，bin-log dump线程会通知slave，并将响应的bin-log变化内容发送给slave
> * MySQL slave原理：主从同步开启后，slave机器上会创建I/O线程和SQL线程，master机器上的bin-log dump线程会将bin-log的内容发送给I/O线程，此I/O线程接收到bin-log内容后，再将内容写入到本地的relay-log。SQL线程读取I/O线程写入的relay log，并且根据relay log的内容对slave数据库做相应的操作
> * 查看进程命令：show processlist;

***

> MySQL配置示例（192.168.3.71做master，192.168.3.72做slave）

## MySQL主从配置方法
> master机器上配置步骤详解
   
    vim /etc/my.cnf                       #编辑主库配置文件
    server-id = 1                         #用来标识mysql集群主从关系,master = 1 ,其他从库往后面排。
    log-bin = mysql-bin                   #定义bin-log 文件名字
    
    systemctl restart mysqld              

    create user 'tongbu'@'192.168.3.72' identified by '123456';           #创建tongbu用户及密码，并授权哪个IP能连接
    
    grant replication slave on *.* to 'tongbu'@'192.168.3.72' identified by '123456';     #授权IP地址主机可以使用tongbu用户连接主库
    
    show master status;                   #查看bin-log文件给从库连接
    
> slave机器上配置步骤详解

    change master to
    master_host='192.168.3.71',master_user='tongbu',master_password='123456',master_log_file='mysql-bin.000002',master_log_pos=398;              #连接主库，注意此bin-log文件要修改成主库的
    
    start slave;                             #开启从库，stop slave;为关闭从库
    
    show slave status\G                      #查看主从连接，显示一下信息为建立主从同步成功

     
    #I/O和SQL线程都显示YES表示主从连接正常，主从同步建立成功
    Slave_IO_Running: Yes                  
    Slave_SQL_Running: Yes
       


