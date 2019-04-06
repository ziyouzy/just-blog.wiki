1.首先从官网下载ubuntu16.x桌面版

http://releases.ubuntu.com/?_ga=2.166166075.403283111.1539048505-1439669009.1526052121 默认使用16.x为长期版本
2.设置root账户用户名与密码

sudo passwd root su root
3.安装lamp环境
sudo apt-get update
apt-get install tasksel
sudo tasksel
4配置mysql:
(1).以root权限登录mysql"mysql -u root -p",登录成功证明mysql初安装成功
(2).创建全域账户：
命令:
CREATE USER 'username'@'host' IDENTIFIED BY 'password';
说明：
username：你将创建的用户名
host：指定该用户在哪个主机上可以登陆，如果是本地用户可用localhost，如果想让该用户可以从任意远程主机登陆，可以使用通配符%
password：该用户的登陆密码，密码可以为空，如果为空则该用户可以不需要密码登陆服务器

(3).给账户赋予适当的权限：
授权：GRANT ALL PRIVILEGES ON *.* TO ‘username’@‘%’ IDENTIFIED BY 'password’；

(4)刷新权限：FLUSH PRIVILEGES;

5.安装phpmyadmin
apt-get install phpmyadmin

首页软连接:
必须建立一个软连接，进入/var/www/html，输入:
sudo ln -s /usr/share/phpmyadmin phpmyadmin
重启apache：
一、Start Apache 2 Server /启动apache服务

/etc/init.d/apache2 start

or
$ sudo /etc/init.d/apache2 start

二、 Restart Apache 2 Server /重启apache服务

/etc/init.d/apache2 restart

or
$ sudo /etc/init.d/apache2 restart

三、Stop Apache 2 Server /停止apache服务

/etc/init.d/apache2 stop

初始化密码，调试mysql数据库（设置root登录，无密码登录等）

创建yunhuan_UI、yunhuan_backgound高权限本地帐号
创建door表，Void_node表：


6.安装mysql开发依赖库
sudo apt-get install libmysqlclient-dev（必须安装） sudo apt-get install mysql-server（先尝试运行，如缺少相关依赖库再安装） sudo apt-get install mysql-client（先尝试运行，如缺少相关依赖库再安装）
7.安装qt依赖库（libgl1）
sudo apt-get install libgl1-mesa-dev（这个可以解决"cannot find -lGL"的问题）
7.安装qt
https://blog.csdn.net/arackethis/article/details/42837675（基础教程）
 https://download.qt.io/archive/qt/（版本库） 
默认使用5.7为长期版本号
8.将程序源代码以及文件夹复制到电脑，基于qt生成发布版
9.删除源代码文件，只保留执行文件
10.赋予执行文件777权限
chmod -R 777 ***
11.完成


附录：

