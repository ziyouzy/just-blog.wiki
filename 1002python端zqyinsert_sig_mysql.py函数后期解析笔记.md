### 已经找到了dataframe，series，py数组（list的转化方式）
### dataframe截取某一列会变成series，(如df_zqy["id"])，截取一行依然是dataframe（如df_zqy.tail(1))。
### 可以将series转化为py原生list----------list（df_zqy["MACD"]）
### 具体用法：
### df_zqy =df.tail(1)
### id =list（df_zqy["MACD"]）[0]

### 已经完成了当前很复杂的一条updae（mysql语句）。这一步实在python端完成的，最后的最后，添加redis广播至golang端，为golang端准备好之后的操作

### 接下来需要做三件事：
### 1.检查一遍golang端的各项功能，查看是否存在遗漏，绘制golang与python整体功能树
### 2.检查一遍python端的各项功能，查看是否存在遗漏，绘制golang与python整体功能树
### 3.功能树的最末端其实是日末mysql录入完成后的togolang端的redis广播，看看有没有必要写一下之后的操作，比如基于mysql内当日数据的判断预警