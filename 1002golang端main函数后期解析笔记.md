### 在定义lastdaybasemodel后面存在匿名函数（内部存在var sig_names=[...]string{“m5s”，“m15s“，“m30s”，“m1h“，“macd“}）
这个函数是一个阻塞的结构，因为存在着管道c_getsubformpythonservice，管道有数据的时候会把数据传输到一个较为核心的函数:Getsigandcount()，目前这个函数既会处理日常数据，也会处理日末数据。这里进入Getsignandcount（）函数内部，可以发现，如果是日末函数，会识别到day_sig身份字符串，函数还并没有设计具体的操作代码，而是简单地打印，然后return。
### 继续解释Getsignandcount()这个函数，这个函数是用来判断已经生成的数据，包括price数据，以及合成信号数据，比较，判定数值的大小，触发预警，而并不会生成任何新数据，当然了，以后会生成预警字符串
