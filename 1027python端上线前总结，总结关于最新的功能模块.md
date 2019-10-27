### 1.添加了定时修改合成信号随机采样列表，是由一个时钟和一个函数组成的，时钟会驱动这个函数
### 2.主函数内部使用了一个if num_msg not in Dailystocklist来判定是否进行对应股票的后续操作，功能实现存在于func_Listen_and_setting_msg()函数的第63行
### 3.需要重点留意的是，num_msg的格式标准是否和Dailystocklist列表中的各个元素标准一致