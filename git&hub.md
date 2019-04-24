### 安装git：
### sudo apt-get install git

### 配置用户名，邮箱（与github上账户相同）：
### git config --global user.name "xxx"
### git config --global user.email "你的邮箱地址"

### 配置完成后，需要创建验证用的公钥，因为git是通过ssh的方式访问资源库的，所以需要在本地创建验证用的文件。使用命令：
### ssh-keygen -C 'you email address@gmail.com' -t rsa（注意ssh与-keygen之间没有空格）会在用户目录~/.ssh/下建立相应的密钥文件。

### 创建完公钥后，需要上传。使用命令cd ~/.ssh进入~/.ssh文件夹，输入gedit id_rsa.pub打开id_rsa.pub文件，复制其中所有内容。接着访问http://git.oschina.net/profile网页，点击SSH公钥，标题栏可以随意输入，公钥栏把你刚才复制的内容粘贴进去就OK了。


====
## https://www.cnblogs.com/lxm20145215----/p/5905765.html

### 关于remote等其他细节
### https://blog.csdn.net/lamp_yang_3533/article/details/80379246