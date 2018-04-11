jQuery是一个JavaScript函数库


jquery库包含以下功能：
1.HTML元素选取  2.HTML元素操作   3.css操作    4.HTML事件函数    5.JavaScript特效和动画  6.HTML DOM 遍历和修改  7.ajax

$(document).ready(function(){
 
   // 开始写 jQuery 代码...
 
});

这是为了防止文档在完全加载（就绪）之前运行jquery代码，即在DOM加载完成后才可以对DOM进行操作。
如果在文档没有完全加载之前就运行函数，操作可能失败。下面是两个具体的例子：
1、试图隐藏一个不存在的元素
2、获得未完全加载的图像的大小


简洁写法（与以上写法效果相同）:

$(function(){
 
   // 开始写 jQuery 代码...
 
});

$("ul li:first")	                             选取第一个 <ul> 元素的第一个 <li> 元素
$("ul li:first-child")	                             选取每个 <ul> 元素的第一个 <li> 元素
$("[href]")	                                     选取带有 href 属性的元素	
$("a[target='_blank']")	                             选取所有 target 属性值等于 "_blank" 的 <a> 元素	
$("a[target!='_blank']")	                     选取所有 target 属性值不等于 "_blank" 的 <a> 元素
$(":button")	                                     选取所有 type="button" 的 <input> 元素 和 <button> 元素
$("tr:even")	                                     选取偶数位置的 <tr> 元素	
$("tr:odd")                                          选取奇数位置的 <tr> 元素
