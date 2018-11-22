## 在paintEvent中调用upDate之后，会存在大量的内存泄漏。
## Qt文档中特别强调，在paintEvent中要避免使用upDate和rePaint，否则会出现不可预知的问题
## https://blog.csdn.net/qq981091829/article/details/79373384
## QWidget中update不执行paintEvent解决方案
## https://blog.csdn.net/u014597198/article/details/52681917
## 当调用update()，repaint()的时候，paintEvent()会被调用，当界面有任何改变的时候，paintEvent()也会被调用