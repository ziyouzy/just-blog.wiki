### main.go中的beego.BConfig.WebConfig.StaticDir["/abc"] = "swagger"
### 以及
### index.html中的url:"http：//localhost:8080/swagger.json"是有联系的，前者直接决定了网页是否为404，一切都是基于web服务，"/abc"用来替换网址字段"swagger"
### 后者是那个内部搜索框的内容
### 载入网页时会分两步，先会根据前者加载网页外部框架，在通过后者加载网页内部具体内容
### 同时后者的路径不能是绝对路径而是必须是web路径