已经找到了dataframe，series，py数组（list的转化方式）
dataframe截取某一列会变成series，(如df_zqy["id"])，截取一行依然是dataframe（如df_zqy.tail(1))。
可以将series转化为py原生list----------list（df_zqy["MACD"]）
具体用法：
df_zqy =df.tail(1)
id =list（df_zqy["MACD"]）[0]