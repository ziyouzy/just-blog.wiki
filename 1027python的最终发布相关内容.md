### 1.程序的打包：
### https://jingyan.baidu.com/article/fcb5aff769b4efedaa4a711c.html
### 使用的是pyinstaller,命令行格式为：pyinstaller main.py

### 2.打包细节：
### TA_lib需要本地安装动态链接库，所以不能直接通过pyinstaller打包，需要先去获得TA_lib的动态连接库源代码，编译成库文件，在复制到服务器对应的位置，使用pyinstaller生成的文件就可以正常运行了

### 3.有一种更方便的方法把文件以及文件夹上传到远程服务器：scp
### https://www.cnblogs.com/withfeel/p/10635873.html
### 最常用命令为：
### 例如：scp -r test root@192.168.0.101:/var/www/ 把当前目录下的test目录上传到服务器的/var/www/ 目录

### 4.让程序后台运行：
### https://segmentfault.com/a/1190000017955583


