## flex布局
```text
1.先从整体上布置,采用flex的形式布局.

2.调整图片距离顶部的距离.

3.设置flex的对齐方式是列对齐之后,再进行居中处理.

4.处理图片方面,细微之处就是圆角的修理.

5.文本方面,分为2种,一种加粗设置字体即可.一种还需要加轮廓线,这种就是在外边包着就可以了.

6.关于背景色的设置，设置在body（微信里面默认是page）.
```

### flex布置
```
按照列对齐
flex-direction: column;

居中处理
align-items: center;

设置文字加粗
font-weight: bold;

设置文字和边框居中
text-align: center;

设置边框
border: 1px solid hsla(191, 38%, 58%, .9);

设置圆角
 border-radius: 4em;
 
 1em=16px;
```
### 移动设备的分辨率和rpx
```text
为什么模拟器下ip6的分辨率是375,而设计图一般给750?

如何适配不同的机型?
```

移动设备的分辨率与rpx

![](https://upload-images.jianshu.io/upload_images/7505161-d646e4f5dec81309.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**pt - 逻辑分辨率,长度单位**

**px - 物理分辨率,与屏幕长度没有关系.物理像素点.描述的是点个数.**

像素的好坏与物理分辨率有关.

Reader(每个px下面包括多少个pt)-视觉提升度,就是清晰度的提升.但是人的视觉识别是有界限的.增加到3.就不会有太大的效果.

PPI(DPI) - 每个单位上面可以喷墨的点数. 

屏幕尺寸 - 指的是对角线距离.

PPI算法: 320^320+280^480 之和 开平方 / 3.5英寸

勾股定理...
### 总结
```text
小程序显示的是pt,设计师给的是px.所以存在着运算关系.

1个pt(逻辑像素)可以由1个px(物理像素)构成,也可以有2个,还可以有3个甚至更多.

iphone6下2个px才构成1个pt.
```
### rpx的作用

**如何做不同分辨率设备的自适应?**

```text
以iPhone6物理像素750X1334为视觉进行设计,而小程序中使用rpx为单位.

iphone6下 1px = 1rpx = 0.5pt

使用rpx小程序会自动在不同的分辨率下进行转换,而使用px为单位不会.
```
为什么要用iPhone6的物理分辨率来做设计图?
```
iphone6下 1px = 1 rpx
iphone6 plus 1px = 0.6rpx
所以不是所有的单位都适合rpx
```








