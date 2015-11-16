##安装
###     开发工具
>STS      [链接下载网址](http://spring.io/tools/sts)
>eclipse [链接下载网址](http://www.eclipse.org/downloads/)
### JDK安装
>jdk[链接下载地址](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html%EF%BC%8C)
### Marven环境
>marven[链接下载地址](http://maven.apache.org/download.cgi)
#### Tomcat
>tomcat[链接下载地址](http://tomcat.apache.org/download-80.cgi)
>jboss[下载链接地址](http://wildfly.org/downloads/)

  以上文件下载完成后，将JDK安装，安装完成后，进行配置。
  >找到我的电脑，右键属性，选择高级系统设置，会有一个弹出框弹出，然后选择本机用户的用户变量进行配置。
  >新建环境变量， JAVA_HOME,内容是安装的jkd的地址。
   如图：
   ![图1](./QQ图片20151020215749.png)

   变量名：JAVA_HOME
   变量值：jdk地址

 >新建CLASSPATH,设置内容如下
 ![Alt text](./豆芽图片20151022121229370.png)

   变量名：CLASSPATH
   变量值：.;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar

  Path :  %JAVA_HOME%\bin;   

  执行cmd命令，输入javac，出现jdk命令，表示配置成功
  
>新建marven变量

![Alt text](./豆芽图片20151022170555971.png)

path  ;%M2_home%\bin

执行cmd命令，输入 mvn  -version 出现版本号显示配置成功

再进行下面的操作，打开STS, 操作windows->preferences->maven
![Alt text](./QQ图片20151024223521.jpg)

指向maven下载安装包

>jboss配置
 ![Alt text](./豆芽图片20151022192756716.png)

path  ;%JBOSS_HOME%\bin;

##jboss安装与配置

查看sts版本对应的eclipse版本，再找对应的jboss版本插件
我的sts3.7.1的版本是eclipse4.5.1使用安装插件地址
[安装地址](http://download.jboss.org/jbosstools/mars/stable/updates/)
安装jboss必须要安装插件，最好是把插件下到本地进行安装

[安装jboss插件方法](http://tools.jboss.org/downloads/jbosstools/mars/4.3.0.Final.html#update_site)

sts->help->install new software->add->起名字，第二项添加上面的本地地址，确定，执行下一步，取消链接网络更新的选项，下一步。。。。，finish,安装即可。

##tomcat安装配置如下
STS选择菜单栏中的window—>preferences->Server->Runtime Environment 新建tomcat服务器，目录地址指向对应下载的tomcat安装包

在视窗中找到Server，新建Server，选择tomcat8.0服务器，创建成功
![Alt text](./QQ图片20151024225611.jpg)

这样服务器就创建成功，选择对应的项目拖动这里，各项目再进行对应的设置就可以了。
应该是需要各服务器的tomcat配置信息，可以问一下开发。
