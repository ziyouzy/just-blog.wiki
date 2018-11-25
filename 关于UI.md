## Qt Charts
## https://blog.csdn.net/angon823/article/details/78260033
## 可以将QPushButton的边框和背景去掉，只显示字符吗？
## https://bbs.csdn.net/wap/topics/380185939
## mysql多表联合查询
## https://blog.csdn.net/qi_fei/article/details/55270742

qwidget的继承与重载
https://blog.csdn.net/l1216766050/article/details/80209110
重载一般都是重新设计protected成员
//customGroup.h
#ifndef CUSTOMGROUPBOX_H
#define CUSTOMGROUPBOX_H
 
#include <QGroupBox>
 
class customGroupBox : public QGroupBox
{
    Q_OBJECT
 
public:
    customGroupBox(QWidget *parent);
    ~customGroupBox();
 
protected:
    virtual void paintEvent(QPaintEvent* event);    // 这是重载QWidget的方法
};
 
#endif // CUSTOMGROUPBOX_H


#include "customGroupBox.h"
 
customGroupBox::customGroupBox(QWidget *parent) : QGroupBox(parent)
{
 
}
 
customGroupBox::~customGroupBox()
{
 
}
 
void customGroupBox::paintEvent(QPaintEvent* event)
{
    /*这里写上你需要绘制的方法即可, 注意这里的坐标系统是局部的*/
}