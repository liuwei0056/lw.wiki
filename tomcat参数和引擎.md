## 源码安装tomcat

> 上传并解压tomcat软件包至指定目录即可，tomcat软件包不需要编译安装

    tar zxf apache-tomcat-8.0.39.tar.gz

    cp -r apache-tomcat-8.0.39 /usr/local/tomcat_1

> 上传JDK软件包并配置jdk环境变量

     tar zxf jdk1.8.0_131.tar.gz

     mv jdk1.8.0_131 /usr/local/jdk

     vim /etc/profile                              #使用jdk软件包需要添加JAVA_HOME永久环境变量
     export JAVA_HOME=/usr/local/jdk/

>  启动tomcat

     /usr/local/tomcat/bin/startup.sh             #启动tomcat

     /usr/local/tomcat/bin/shutdown.sh            #停止tomcat

>  tomcat默认发布目录

     /usr/local/tomcat/webapps/                #如需使用默认/访问，把网站代码文件放到/usr/local/tomcat/webapps/ROOT/目录下面

***

## yum安装tomcat
 
> yum安装tomcat和jdk

    yum install -y tomcat
    
    yum install -y *jdk   

> 查看安装目录

    rpm -ql tomcat    

> yum安装的jdk在更改Apr连接器编译native的时候会报错，提示没有JAVA_HOME环境，错误如下

    [root@localhost native]# ./configure --with-apr=/usr/bin/apr-1-config
    checking build system type... x86_64-unknown-linux-gnu
    checking host system type... x86_64-unknown-linux-gnu
    checking target system type... x86_64-unknown-linux-gnu
    checking for a BSD-compatible install... /usr/bin/install -c
    checking for working mkdir -p... yes
    Tomcat Native Version: 1.2.10
    checking for chosen layout... tcnative
    checking for APR... yes
    configure: APR 1.4.8 detected.
    setting CC to "gcc"
    setting CPP to "gcc -E"
    checking for JDK location... configure: error: Java Home not defined. Rerun with --with-java-home=... parameter
    
***

## tomcat连接器介绍
> * tomcat连接器有bio、nio、apr三种运行模式
> * bio（blocking I/O，阻塞式I/O操作），是传统的Java I/O操作，老版本默认使用模式，性能最差，没有经过任何优化处理和支持。
> * nio(non-blocking I/O)，是一种新的I/O操作方式，拥有更好的并发运行性能，新版tomcat已经默认使用这种模式。
> * Apr，这种模式大大地提高Tomcat对静态文件的处理性能。从操作系统级别来解决异步的IO问题，大幅度的提高性能，大公司一般使用这种模式。

***

## tomcat修改成Apr模式

> 1、安装apr

    yum install apr apr-devel apr-utils apr-utils-devel -y

> 2、安装native

    cd /usr/local/tomcat/bin/
    tar xzfv tomcat-native.tar.gz
    cd tomcat-native-1.1.33-src/native/
    
    ./configure --with-apr=/usr/bin/apr-1-config
    make && make install

> 3、设置环境变量

    vim /etc/profile
    
    export CATALINA_OPTS=-Djava.library.path=/usr/local/apr/lib

> 4、修改配置文件参数为Apr
  
    <Connector port="8080" protocol="HTTP/1.1"
                connectionTimeout="20000"
                redirectPort="8443" />
    
    把上述参数中protocol的值修改为:
    protocol="org.apache.coyote.http11.Http11AprProtocol"

> 查看是否修改成功

    tail -fn 50 /usr/local/tomcat_1/logs/catalina.out

    出现["ajp-apr-8009"]参数字样则表示修改Apr连接器成功

***

## tomcat参数优化
   
> 除了修改连接器之外，还可以修改配置文件server.xml优化

    <Connector port="8080"   
        protocol="org.apache.coyote.http11.Http11NioProtocol"  
           connectionTimeout="20000"  
           redirectPort="443"   
           maxThreads="5000"                        #最大并发连接数
           minSpareThreads="20"                     #保持空闲连接数
           acceptCount="10000"                      #最大连接数
           disableUploadTimeout="true"              #上传文件不超时
           enableLookups="false"   
           URIEncoding="UTF-8" />

> 修改JVM内存方法

    vim /usr/local/tomcat/bin/catalina.sh
    
    CATALINA_OPTS="$CATALINA_OPTS -Xms512M -Xmx1024M -Xmn100M -XX:SurvivorRatio=4"


    