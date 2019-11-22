### QByteArray的功能和unsigned char或者char一样，可以用于最基层的数据通信逻辑
### QByteArray类很强大，可以把符合16进制数标准的字符串转化为QByteArray:
### QString str="55AA010203";
### b =QByteArray::fromHex(str.toLatin1())
### m_tcpscoket->write(b);
-------
