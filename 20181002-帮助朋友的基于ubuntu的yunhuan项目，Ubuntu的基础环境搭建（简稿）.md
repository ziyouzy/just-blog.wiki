# 1.首先从官网下载ubuntu16.x桌面版
http://releases.ubuntu.com/?_ga=2.166166075.403283111.1539048505-1439669009.1526052121
默认使用16.x为长期版本
# 2.设置root账户用户名与密码
sudo passwd root
su root
# 3.安装lamp环境
## sudo apt-get update
## apt-get install tasksel
## sudo tasksel
## sudo apt-get install vsftpd(ftp可选)
## sudo apt-get install openssh-server（sftp可选）
## 配置mysql（其实没啥可配置的）
## 安装phpmydamin
## 首页软连接
## 安装FileZilla
## https://blog.csdn.net/stubbornness1219/article/details/50909760
## https://jingyan.baidu.com/article/9113f81b24aa9a2b3214c721.html
# 4.安装phpmyadmin，初始化密码，调试mysql数据库（设置root登录，无密码登录等）
## 这个解决初始化数据库无法登陆的方法很有用：
## https://blog.csdn.net/qq_35846773/article/details/80992155
## https://www.osyunwei.com/archives/2014.html（Mysql忘记默认密码的重置方法）
## https://blog.csdn.net/sjshenjian/article/details/54576293（Mysql初始化root密码和允许远程访问）
## http://blog.sina.com.cn/s/blog_755f73940101rsrj.html（Phpmyadmin默认允许空密码设置）
先设置mysql管理员账户的密码，如有必要再进行允许空密码登录的操作，在配置lamp环境的界面会提示你设置mysql登录密码，要自己观察不要错过
# 5.安装mysql开发依赖库
sudo apt-get install libmysqlclient-dev（必须安装）
sudo apt-get install mysql-server（先尝试运行，如缺少相关依赖库再安装）
sudo apt-get install mysql-client（先尝试运行，如缺少相关依赖库再安装）   
# 6.安装qt依赖库（libgl1）
sudo apt-get install libgl1-mesa-dev（这个可以解决"cannot find -lGL"的问题）
# 7.安装qt
https://blog.csdn.net/arackethis/article/details/42837675（基础教程）
https://download.qt.io/archive/qt/（版本库）
默认使用5.7为长期版本号
# 8.将程序源代码以及文件夹复制到电脑，基于qt生成发布版
# 9.赋予执行文件777权限
chmod -R 777 ***
# 11.将系统无线网络禁用，软件即可顺利运行
# 12
# qt的组件拆卸与安装：
## https://stackoverflow.com/questions/22775906/how-to-update-component-in-qt-5-2-1
水浸