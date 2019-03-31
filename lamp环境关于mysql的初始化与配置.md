### 1.使用通用方法安装lamp环境，一定要注意配置root密码的环节步骤，记住配置的密码
### 2.lamp环境安装完成后，以root权限登录mysql"mysql -u root -p",登录成功证明mysql初始化完成
### 3.创建全域账户：
命令:

CREATE USER 'username'@'host' IDENTIFIED BY 'password';

说明：

    username：你将创建的用户名
    host：指定该用户在哪个主机上可以登陆，如果是本地用户可用localhost，如果想让该用户可以从任意远程主机登陆，可以使用通配符%
    password：该用户的登陆密码，密码可以为空，如果为空则该用户可以不需要密码登陆服务器

### 4.给账户赋予适当的权限：

授权：GRANT ALL PRIVILEGES ON  *.* TO ‘username’@‘%’ IDENTIFIED BY 'password’；


查看一下你的php.ini文件（在你的php安装目录下），如果你是在linux系统，查找;
;extension=php_mbstring.dll
如果在linux系统下，去除前面的分号，改为extension=php_mbstring.so。
如果在widows系统下，直接去除前面的分号即可。
注意查找一下，你的php目录下的ext子目录下有无php_mbstring.dll文件

刷新权限：FLUSH PRIVILEGES;

格式：grant 权限 on 数据库名.表名 to 用户@登录主机 identified by "用户密码"；*.*代表所有权；

## GRANT ALL PRIVILEGES ON *.* TO 'mysql'@'localhost’ WITH GRANT OPTION   赋予mysql最高权限；

@ 后面是访问MySQL的客户端IP地址（或是 主机名） % 代表任意的客户端，如果填写 localhost 为本地访问（那此用户就不能远程访问该mysql数据库了）。

### 创建完成后讲网络设置成固定ip，用其他同域widnow电脑通过navicat（原来是使用phpmyadmin）远程登录数据库，创建节点注册表

### MySQL无法远程连接解决方案
### https://www.cnblogs.com/gotodsp/p/5673933.html


再然后，建立软连接
https://jingyan.baidu.com/article/9113f81b24aa9a2b3214c721.html
在然后会遇到mbstring问题，优先用重启方式解决

