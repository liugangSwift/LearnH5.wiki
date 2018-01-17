字体大小：font-size
字体粗细：font-weight
字体颜色：color
文本修饰：text-decoration
行高: line-height
文本的缩进：text-indent
文本的对齐：text-align
背景重复：background-repeat
背景是否滚动：background-attachment
背景定位：background-position

### CSS
margin
padding
border
display
标准模式与怪异模式
1.盒子模型
盒模型是指在css布局中，html中的每个元素在浏览器中的解析都可以被看做一个盒子，拥有盒子一样的外形和空间。
由margin,border,padding,content四部分组成

1.1. margin
1.1.1
语法：margin-top|right|bottom|left:length;
每个元素有上右下左四个方位的外边距，可以分别用四个属性来声明。
margin-top:10px;// 设置上边距10px
margin-right:10px; // 设置右边距10px
margin-bottom:10px; // 设置底边距10px
margin-left:10px; //设置左边距10px

1.1.2 margin 的几种不同写法
a) .main { margin:10px 20px 10px 20px;} 这四个值分别设置类名为main的模块上、右、下、左四个方位外边距的值
b) .main {margin: 10px 20px;} 这两个值分别设置类名为main的模块的上下，左右的外边距
c) .main {margin:10px 20px 10px;} 第一个设定上外边距，第二个设定左右外边距，第三个设定下外边距
d) .main { margin:10px;} 如果就一个值的话，就设定了四个方向的外边距都是10px
e) .main { margin:20px auto;} 上下两个方位的值都为20px,左右两个方位的外边距自动适应居中

1.1.3 竖向margin的叠加
margin横向上是加法，但是在竖向上却会产生叠加的现象，并会去上下间距的其中最大者生效
1.1.4 margin对行标签的影响
行属性标签直接设置margin时，横向起作用，竖向无效
1.1.5 IE6的横向双倍margin bug 解决方案: display:inline;
IE6在特定的条件下，将设置的横向的margin值变成双倍，条件是
1. 元素必须浮动
2. 元素必须具有横向margin, marigin-left, margin-right
3. 元素必须是块元素
4. 浏览器必须是ie6

1.2 padding
1.2.1 元素的内边距
语法：
padding-top|left|bottom|right:length;
padding属性定义元素边框与元素内容之间的空白区域
padding的几种写法同margin

1.3 border
元素的边框是围绕元素内容和内边距的线
语法：border-top|right|bottom|left:length border-width | border-style | border-color;
border 简写属性，用于把边框的所有属性设置到一个声明中：
border: 1px solid red;
border-left: 1px solid #fff;
solid:实线
dotted:点线
dashed：虚线

1.3 display
规定元素应该声称的框的类型
语法：display:block | none|inline|inline-block|table
block: 该元素以块属性显示
none: 该元素隐藏，不会被显示
inline:以行内属性显示
inline-block:行内块元素
table:作为块级表格来显示（类似table）
1.4 标准模式
标准的盒模型是由w3c提出，他的计算方法是
占得空间的宽度：内容的宽度+左右内边距的宽度+左右边框的宽度+左右外边距的宽度
1.5 怪异模式
由于各个浏览器设计的不同，盒模型在不同的浏览器中的表现也不同
怪异模式：是指在IE6以及更早的IE版本下盒模型的计算方法：
所占空间宽度等于内容+外边距

1.6 标准模式和怪异模式的异同点
相同点：都是由margin、border、padding、content组成
不同点：计算宽、高方法的不同
标准模式下：盒子的总宽度=margin+border+padding+content
怪异模式下：所占的总宽度=内容+外边距

