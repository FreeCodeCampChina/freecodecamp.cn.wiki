Confirm the Ending项目编程中，要求检查一个字符串(str)是否以指定的字符串(target)结尾。

如果是，返回true;如果不是，返回false。

问题：我的代码所有的都能通过验证，除了一个**confirmEnding("He has to give me a new name", "me") 应该返回 true.** 报错。

我认为是题目错了，有没有小伙伴有同样问题。求高手解答，谢谢。

我的代码如下：
```
function confirmEnding(str, target) {
  if(target.length===1){
  mystr=str.split("");
  if(mystr[mystr.length-1]===target){ 
  return true;
  } else{
    return false;
  }
  }else{
   mystr=str.split(" ");
  if(mystr[mystr.length-1]===target){ 
  return true;
  } else{
    return false;
  } 
  }// "Never give up and good luck will find you."
  // -- Falcor
}
```

***
好的代码应该是优雅简洁的。
```
function confirmEnding(str, target) {
  // "Never give up and good luck will find you."
  // -- Falcor
  if(str.substr(str.length-target.length)==target){
    return true;
  }else{
    return false;
  }
}
confirmEnding("Bastian", "n");
```