### 1.datewidget本身对于数据交互的信号与槽链接只能有两个，不能再多了，目的是为了操作简洁，其实现在已经得到了完善：
serviceLtdDataWidget_newupdate是消息接收功能槽，用来从外界获取所有的数字量;timerSlot_UpdateandJudgeAndPostWARN()如名称所示，是datewidget内部用来更新、实时显示、判断数字量的槽函数，同时也负责把报警向外、向业务逻辑下游传递
### 2.现在的目标时需要确保datewidget的上游只有一个数据传输信号，这样才能最省事的创建一拖二datewidget
### 3.目前的情况时当前上游数据是来自于主函数中的，并且主函数中有一个时钟，负责时刻更新存在于主函数中的变量，在通过上边提到的datewidget内的公有函数serviceLtdDataWidget_newupdate进行更新，除此之外上游连接至datewidget的所有槽只是类似界面出现与消失的功能函数，不存在其他的数据交互了
### 数据交互之外的其他信号槽统计如下：
### 1.connect(myLtdsettingPage,SIGNAL(sig_toltdwidgetforresetallonline(QString)),MyLTDDataWidget,SLOT(slot_resetonline(QString)));负责更新设备是否挂载
### 2.除此之外是btn_home，btn_key，btn_setting，分别控制着datewidget的出现，消失，消失### 
### 没有其他后置的槽了，发出的信号属于向下游传递，不在这里的讨论范围内

