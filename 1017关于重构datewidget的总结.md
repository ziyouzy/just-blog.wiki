### 1.datewidget本身对于数据交互的信号与槽链接只能有两个，不能再多了，目的是为了操作简洁，其实现在已经得到了完善：
serviceLtdDataWidget_newupdate是消息接收功能槽，用来从外界获取所有的数字量;timerSlot_UpdateandJudgeAndPostWARN()如名称所示，是datewidget内部用来更新、实时显示、判断数字量的槽函数，同时也负责把报警向外、向业务逻辑下游传递
### 2.现在的目标时需要确保datewidget的上游只有一个数据传输信号，这样才能最省事的创建一拖二datewidget
### 3.目前的情况时当前上游数据是来自于主函数中的，并且主函数中有一个时钟，负责时刻更新存在于主函数中的变量，在通过上边提到的datewidget内的公有函数serviceLtdDataWidget_newupdate进行更新，除此之外上游连接至datewidget的所有槽只是类似界面出现与消失的功能函数，不存在其他的数据交互了
### 数据交互之外的其他信号槽统计如下：
### 1.connect(myLtdsettingPage,SIGNAL(sig_toltdwidgetforresetallonline(QString)),MyLTDDataWidget,SLOT(slot_resetonline(QString)));负责更新设备是否挂载
### 2.除此之外是btn_home，btn_key，btn_setting，分别控制着datewidget的出现，消失，消失### 
### 没有其他后置的槽了，发出的信号属于向下游传递，不在这里的讨论范围内
### 从主题看来，接住上游的数据，无非是两种方式，一种是用槽接，一种是用公有函数接，现在再去看看有没有其他的数据交互公有函数：还有一个void ltd_change_mypos(int i);他是被主函数调用的，具体负责的是点击大按钮时，datewidget的位移变化，这个功能以及所连带的函数是必须的，我已经开始进行了相关组建的重构，目前较顺利，现在模仿doordailog设计datewidget中新的触发函数，传递按钮的objetcname
### ------
### 已经成功的完成了新的mypos信号与槽，实现了和数据一样的，视图上也是只有一个链接信号槽
### --------
### --------
### --------
### 总结一下datawidget的状态：
### btn_home,btn_kt,btn_zndb,btn_ups,btn_env,btn_safe---不通过主函数，而是直连至datewidget的slot_ChangePOSbyBtnObjentname()，控制着视图动画切换
### 另外一个是数据上的信号槽，是一个发起于主函数中的时钟信号槽，信号来自主函数中的时钟，槽链接至主函数中的数据更新函数，函数内有数据库模块，也会将数据发送至datewidget的功能函数，还会调用一个datewidget里的公有函数，进行数据的加工，ui的更新
### 再总结一下yibiaowidget的状态：
### yibiaowidget的数据交互更像是订阅广播的机制，yibiaowidget是订阅方，datewidget是广播源，但是同样必需要信号与槽的链接，yibiaowidget只存在一个链接：信号（广播源）是datewidget中的void sig_postWARN(QString str);槽（订阅方）是yibiaowidget的slot_WARNfromDateWidget

