var myArr="0_0 (: /-\ :) 0-0";//这是一个特殊的字符串
var edg=/[\W]/g;
var edg1=/[^a-zA-Z0-9]/g;//定义新的正则规则
myArr.replace(edg,"")  //="000-0";
myArr.replace(edg1,"") //="0000"
为什么？
