### 如果是这种情况，只有一个字段：
### onlyStr ：= “hahaha”
### joinStr ：= strings.Join([]string{onlyStr},",")
### fmt.Println("joinStr:",joinStr)
### 会输出不包含“，”的joinStr:hehehe
### 另一方面，对于strings.Split("abc;def;",";")
### 则会拆分为3个，分别是，“abc”，“def”，“”