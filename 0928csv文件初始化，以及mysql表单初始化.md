### 1.本地进行csv文件夹初始化，重新下载历史记录，使用py脚本工具Local_csvfolder_init进行csv文件夹，文件，以及文件内容的初始化：
包括取出第一行广告，生成所有的合成信号列，包括1日均线，这一步很顺利
### 2.之后压缩成xz文件，上传至服务器，使用$ xz -d xxx.tar.xz 与$ tar -xvf xxx.tar解压
### 3.之后打包服务器mysql初始化py脚本工具，代码内将ip地址改为localhoust，打包使用pyinstaller进行，pyinstaller安装就位后，直接在main.py所在目录pyinstaller main.py即可（root账户模式下不需要前面添加python3 -m）
