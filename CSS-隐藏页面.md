1.opacity设为0
2.visibility设为hidden
3.display设为none
4.position设为absolute然后将位置设到不可见区域

一、opacity
视觉上的隐藏，实际仍然占据位置并响应用户交互。
任何一个opacity值小于1的元素也会创建一个新的堆叠上下文。
二、visibility
不会响应用户的交互，仍对布局起作用。
如果一个元素的visibility是hidden，同时想要显示它的某个子孙元素，只要将那个子孙元素的visibility显式设置为visible即可。
例子：codepen.io/SitePoint/pen/pdJYpV/
三、display
盒模型都不生成，隐藏元素不占用任何空间。
子孙元素也会隐藏，所以不能实现任何过度动画。
通过DOM依然可以访问到这个元素。
如果一个元素的display是none，它的子孙元素怎么都不可见。
四、position
可以不影响布局但是进行交互。
top:-9999px;
left:-9999px;
不能用于隐藏任何可以获得焦点的元素，不然会导致不可预料的焦点切换。
五、clip-path
clip-path:polygon(0px 0px,0px 0px,0px 0px,0px 0px);
不能与隐藏元素直接交互。