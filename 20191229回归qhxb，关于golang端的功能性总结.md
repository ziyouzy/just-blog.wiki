### main.go中，获取并处理sina数据的代码在169行
### main.go中，接收redis广播在211行
### main.go中，定时get新浪的操作在294行

### 我需要去完善的是211行的Getsigandcount

### IsDailyWaringtime(time_str)){//这个函数就是用来判定是否在保护期之后
### 上面这个函数存在于IsProtectingPeriod中，IsProtectingPeriod函数除了判定保护期间，也内置了首次不报判定
### 今天准备修改首次不报判定功能

### 计划修改为，全天都录入，但是做好前端的过滤标签

### MailorWXMsg内部会激活真正的预警redis广播（MailorWXMsg(isWX bool,num string,sig string,msgs string)）
### 内部第394行，if(isWX){}决定了是否预警

### 已经只保留了15分钟保护期的预警

### 再然后就是py端口了，解决首次报警合成信号显示不全的问题