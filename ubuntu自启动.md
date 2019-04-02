### 1
我是这样解决的 在/home目录下建立 ~/.gnomerc 脚本 cd /home/qt程序目录
./qt程序

这样在系统启动还没进入桌面前就可以启动qt程序 如果不关闭这个qt程序就不能进入桌面 这个方法比较简单

### 2
在 主目录下，即 $HOME路径下新建 或编辑 .gnomerc 文件，将开机启动脚本写在这里
如下:
gedit ~/.gnomerc
#!/bin/bash
cd /home/xxxx/openUI
./openUI&

注意：
./openUI 后面加上 & 让其在后台启动，否则 QT界面会有一半被遮住。
有GUI 界面的程序 必须等 xServer 启动后，再启动才能正常运行。没有GUI的程序可以写到/etc/rc.local中。
而 XServer启动的时候会调用 /etc/X11/Xsession.d/55gnome-session_gnomerc 该脚本的内容就是检测 $HOME/.gnomerc是否存在，如果存在就调用 

### 3
XServer启动的时候会调用

/etc/X11/Xsession.d/55gnome-session_gnomerc

这个脚本的内容就是检测

$HOME/.gnomerc是否存在，如果存在就调用 。

我们将开机启动脚本写在这里就行了。

vim ~/.gnomerc

#!/bin/bash

cd /home/be/PMS_C/env

./run.sh &

总结：

1、没有GUI的程序可以直接写在/etc/rc.local中。

2、有GUI的程序必须等xServer启动后，再启动才能正常运行。

而ubuntu使用的是gnome，所以在这里我们使用.gnomerc文件。
--------------------- 
作者：shell_albert 
来源：CSDN 
原文：https://blog.csdn.net/shell_albert/article/details/45826773 
版权声明：本文为博主原创文章，转载请附上博文链接！

### 另一种方式：
## https://blog.csdn.net/zilanpotou182/article/details/71173361

# **gnome-session-properties**
***
