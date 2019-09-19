### 关于如何替换一个空调:
### 1.将原来的model_xxx数据计算模块删除，复制过来新的model_yyy
### 2.pro配置结束后，系统会提示mainwindow_slot_rnaread.cpp报错,错误存在于对于mapService字典的录入环节，请进行代码替换，安全起见需要rebuild或者删除gcc文件，没有需要动脑的地方，唯一需要注意的是3030e空调，制冷状态需要一次二次调用
### 3.接下来程序会跑起来，但是要沿着mapService向外层寻找流向，可以找到mainwindow_timerslot_changeltddate.cpp中的MyLTDDataWidget->serviceLtdDataWidget_newupdate()，其作为了函数参数，函数的本地存在于ltddatawidgetservice.cpp。
### 3.1从中可以发现，kt会分为两个（kt1,kt2），是因为有些显示的值为float，有些为字符串，这次只保留了回风温度，要注意，只保留了回风温度，但是需要把删除的那两个变量注释掉，有助于下一步修改，运行后，才会提示datawidget中的painEvent的错误
### 4.然后是datawidget中的painEvent,对于显示区的各个修改,注释掉kt的整个模块，也就是整个仪表盘
### 5.datawidget中发现了slot_resetonline,是一个很“遥远的函数”设置页面的clickbox发生改变时，会触发这个函数，但是却很整洁干净的完成了修改当前设置，以及setting.ini的所有功能
