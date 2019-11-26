### main.go中的beego.BConfig.WebConfig.StaticDir["/abc"] = "swagger"
### 以及
### index.html中的url:"http：//localhost:8080/swagger.json"是有联系的，前者直接决定了网页是否为404，一切都是基于web服务，"/abc"用来替换网址字段"swagger"
### 后者是那个内部搜索框的内容
### 载入网页时会分两步，先会根据前者加载网页外部框架，在通过后者加载网页内部具体内容
### 同时后者的路径不能是绝对路径而是必须是web路径

### 必须运行./main才能访问网页，因为程序本身是web服务
### 使用beego的脚本生成执行文件并不能同时起到go build main.go的作用
### 但是依然指向的并不是www所在文件夹，是web服务启动时，将8080端口指向与绑定了web服务程序所在的根目录
### **已经确认，回到第一条：main.go中的beego.BConfig.WebConfig.StaticDir["/abc"] = "swagger"前面的[“/abc”]为目录替换字符串，后面的"swagger"其实就是跑起来的web所指向的服务器文件目录，“swagger”代表了软件自身的相对路径，可以修改问服务器自身的www目录的绝对路径，实现功能的统一"/var/www/html"**
### index.html中的url:"http：//localhost:8080/swagger.json"以及swagger中的dodi格式都可以在www/html/swagger中修改
### 运行beego的时候，其实beego的作用只是一个让编译支持热编译以及api实时调试的工具，beego开启的状态其实是会同时实时更新逻辑代码以及swagger的，但是beego关闭后，你只会拥有工程最新的代码文件，需要进行一次go build main.go才能生成实质上可用的应用程序