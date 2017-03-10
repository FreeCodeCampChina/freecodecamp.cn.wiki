提交代码的时候如下方提交代码也可以测试通过，属于作弊行为。解决办法应该再案例之外隐藏几个不同参数来返回不同结果验证。

`function translate(str) {
  var _s;
  switch(str){
    case "california":
      _s="aliforniacay";
    break;
       case "paragraphs":
      _s="aragraphspay";
    break;
       case "glove":
      _s="oveglay";
    break;
       case "algorithm":
      _s="algorithmway";
    break;
       case "eight":
      _s="eightway";
    break; 
      
      }
  return _s;
}

translate("consonant");
`