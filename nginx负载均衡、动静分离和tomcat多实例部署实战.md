## 概述
> * Tomcat是一款开源的、免费的WEB服务器软件，可以发布静态网页+动态网页（基于Java语言开发的jsp文件）
> * 静态网页是不与后端数据库发生交互的，不需要经常更新，后缀名一般为htm|html|xml|js|css|txt|png|jpg|jpeg|doc的文件
> * 动态网页是需要与后端数据发生交互的，随着数据库里面数据变化而更新的，后缀名一般为asp|jsp|php的文件
> * 企业中经常使用nginx做负载均衡、动静分离，把动态网页转给后端tomcat服务器处理

***

## nginx负载均衡、动静分离+tomcat多实例+jforum部署

> nginx做负载均衡和动静分离，动态网页转给tomcat服务器处理

> tomcat多实例部署，即一台机器部署两个或者以上的tomcat

> 搭建jforum（基于Java语言写的网站代码文件）网站环境部署实战

***

## 部署tomcat多实例和jdk软件

> 上传并解压tomcat软件包至指定目录即可，tomcat软件包不需要编译安装

    tar zxf apache-tomcat-8.0.39.tar.gz

    cp -r apache-tomcat-8.0.39 /usr/local/tomcat_1

    cp -r apache-tomcat-8.0.39 /usr/local/tomcat_2

    
    #如果使用yum安装（yum安装无法部署多实例），则
    yum install -y tomcat
    rpm -ql tomcat                 #查看相关配置文件目录

> 因多实例，端口冲突，所以需要修改其中一个tomcat配置文件

    vim /usr/local/tomcat_2/conf/server.xml 
    #8005端口修改为8006，8009端口修改为8010，8080端口修改为8081

> 上传JDK软件包并配置jdk环境变量

     tar zxf jdk1.8.0_131.tar.gz

     mv jdk1.8.0_131 /usr/local/jdk

     vim /etc/profile                              #使用jdk软件包需要添加JAVA_HOME永久环境变量
     export JAVA_HOME=/usr/local/jdk/

     #如果使用yum安装的jdk则不需要配置环境变量
     yum install -y *jdk   

>  启动tomcat

     /usr/local/tomcat/bin/startup.sh             #启动tomcat

     /usr/local/tomcat/bin/shutdown.sh            #停止tomcat

     /usr/local/jdk1.8.0_131/bin/jar -xf jforum-2.5.0.war            #解压缩jforum-2.5.0.war软件包

>  tomcat默认发布目录

     /usr/local/tomcat/webapps/                #如需使用默认/访问，把网站代码文件放到/usr/local/tomcat/webapps/ROOT/目录下面

> 上传jforum软件包并解压缩

     #一般把jforum软件包上传至/usr/local/tomcat/webapps/会自动解压缩，如果没有自动解压缩，则
     /usr/local/jdk1.8.0_131/bin/jar -xf jforum-2.5.0.war

     
     那么，可以在浏览器使用http://ip:8080/jforum-2.5.0访问了，按照网站提示输入数据库名称、用户、密码即可安装成功！！！

     
     #如果想使用http://ip:8080访问的话，则把网站代码文件拷贝至ROOT目录下
     mv /usr/share/tomcat/webapps/jforum-2.5.0/* /usr/share/tomcat/webapps/ROOT/    

***

## 部署nginx服务器做负载均衡+动静分离

> 修改主配置文件nginx.conf

     #配置负载均衡参数
     
     upsteam tomcat_web {
         ip_hash;
         server 192.168.3.73:8080 weight=100 max_fails=2 fail_timeout=15;
         server 192.168.3.73:8081 weight=100 max_fails=2 fail_timeout=15;
     }

     #配置动态网页转发到tomcat服务器

     location  / {
          proxy_pass http://tomcat_web;
          proxy_set_header Host  $host;
          proxy_set_header X-Real-IP   $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      }
    
     #配置动静分离参数
     
      location ~ \.(htm|html|xml|js|png|jpg|jpeg|txt|doc|css|)$ {
          root html;
          index index.html;
          expures 30d;
        }

***

## tomcat参数

    /usr/local/tomcat/logs/catalina.out          #error日志

    /usr/local/tomcat/logs/localhost_access_log.2019-10-14.txt      //访问日志

    vim /usr/local/tomcat/conf/server.xml 
    <Context path="/" docBase="/data/tomcat/html" debug="0" reloadable="true" />     //修改发布目录

***

## 注意事项：如果启动tomcat提示以下错误信息，请检查JDK环境变量

    Neither the JAVA_HOME nor the JRE_HOME environment variable is defined
    At least one of these environment variable is needed to run this program


    

