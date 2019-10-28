## 概述
> * MySQL主从是什么：当主数据库master发生变化的时候，变化会实时同步（异步复制）到从数据库slave上面
> * MySQL主从有什么用处：可以水平拓展数据库的负载能力，高可用，容错，失败切换，数据备份
> * MySQL主从原理：在master机器上，master库发生事务变化时该事务变化会按照顺序写入到bin-log事务日志文件中，slave机器就会读取bin-log日志文件，并根据日志文件中的事务变化，在slave库中进行相应的更改
> * MySQL master原理：主从同步开启后，master机器上会创建bin-log dump线程，当master数据发生改变时，该事件变化按照顺序写入到bin-log日志文件中，当bin-log日志文件发生变化时，bin-log dump线程会通知slave，并将相应的bin-log变化内容发送给slave
> * MySQL slave原理：主从同步开启后，slave机器上会创建I/O线程和SQL线程，master机器上的bin-log dump线程会将bin-log的内容发送给I/O线程，此I/O线程接收到bin-log内容后，再将内容写入到本地的relay-log。SQL线程读取I/O线程写入的relay log，并且根据relay log的内容对slave数据库做相应的操作
> * 查看进程命令：show processlist;

***

## MySQL主从配置方法
#### master机器上配置步骤详解

> 1、编辑主库配置文件
   
    vim /etc/my.cnf                      
    server-id = 1                         #用来标识mysql集群主从关系,master = 1 ,其他从库往后面排。
    log-bin = mysql-bin                   #定义bin-log 文件名字
    
    #重启MySQL服务并登录    

> 2、创建tongbu用户及密码，并授权从库IP能连接        

    create user 'tongbu'@'从库IP地址' identified by '123456';    

> 3、授权从库主机可以使用tongbu用户连接主库                       
    
    grant replication slave on *.* to 'tongbu'@'从库IP地址' identified by '123456';    

> 4、查看bin-log文件序号给从库连接 
    
    show master status;                   
    
### slave机器上配置步骤详解

> 1、编辑从库配置文件
   
    vim /etc/my.cnf                      
    server-id = 2 

> 2、连接主库，注意此bin-log文件序号要修改成主库的

    change master to
    master_host='主库IP地址',master_user='tongbu',master_password='123456',master_log_file='mysql-bin.000002',master_log_pos=398;   

> 2、开启从库，#关闭从库：stop slave;           
    
    start slave;     

> 3、查看主从连接信息                  
    
    show slave status\G                      

     
###  I/O和SQL线程都显示YES表示主从连接正常，主从同步建立成功
    
    Slave_IO_Running: Yes                  
    Slave_SQL_Running: Yes
       
***

## 锁表、导出和导入数据库

> 在生产环境中，数据库可能会有实时数据写入，为避免配置主从同步时造成两者数据不一致，可以锁表之后再配置主从

    flush tables with read lock;         #锁表，禁止写入
    
    UNLOCK TABLES;                       #解除锁表

> 在做主从之前，如master和slave数据不一致，需要做导出和导入保持两者之间数据一致性，否则之前不一致的数据无法同步过来

    mysqldump -uroot -p jf1 >jf1.sql            #把jf1库导出，名为js1.sql
    
    mysql -uroot -p jf1 <jf1.sql                #把jf1.sql库导入，导入之前需要先新建jf1库

***

## MySQL主主配置方法

> MySQL主主实际上就是在主从的基础上倒过来做一遍就可以了，思路如下，命令可以参考上面主从配置

    1、主主配置实际上就是互做主从，在主从配置的基础上在slave机器的my.conf文件中也新增log-bin = mysql-bin参数
    2、在slave上面新建tongbu用户并授权master可以连接
    3、在master上面连接slave，并开启slave功能

> 然后在master上用 show slave status\G 查看主从连接信息，建立成功如下显示


    Slave_IO_Running: Yes
    Slave_SQL_Running: Yes

***

## MySQL主主配置建立不成功示例

### 示例1，参考方案如下

> 以下信息显示主从连接未成功，请注意看I/O线程显示Connecting（连接）状态，而I/0线程是负责连接master上面的dump线程的，结合error提示，分析问题原因是没有连接上master，检查master上面的selinux是否关闭，防火墙是否关闭，此问题解决     
     
     Slave_IO_Running: Connecting
     Slave_SQL_Running: Yes
     Last_IO_Errno: 2003
     Last_IO_Error: error connecting to master 'tongbu@192.168.3.72:3306' - retry-time: 60  retries: 10
     Last_SQL_Errno: 0
     Last_SQL_Error: 

### 示例1，参考方案如下

> 以下报错信息显示主从连接未成功，请注意看I/O线程yes状态，而SQL线程no状态，证明slave已开启并且I/O线程能接收到master上的dump线程传过来的bin-log内容，也可以写入到本地的relay log文件中。结合SQL线程No状态和error提示的jf2，分析报错可能是因为SQL线程从本地 relay log文件中读取到内容却无法写入到jf2库中导致的报错。原因可能是master中的jf2库是新建的，然后同步过来也要在slave上面新建jf2库，但是salve上面已经存在jf2库了，导致不能新建报错。解决方法就是删除jf2，关闭slave再开启，让jf2能同步过来，此问题解决

     Slave_IO_Running: Yes
     Slave_SQL_Running: No
     Last_SQL_Errno: 1007
     Last_SQL_Error: Error 'Can't create database 'jf2'; database exists' on query. Default database: 'jf2'. Query: 'create database jf2 charset=utf8'
     




