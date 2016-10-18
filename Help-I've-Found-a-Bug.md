有关【数组扁平化】的挑战
代码如下：
var res=[];
function steamroller(arr) {
  // I'm a steamroller, baby
  for (var i=0;i<arr.length;i++){
    if(Array.isArray(arr[i])){
      steamroller(arr[i]);
    }else{
      res.push(arr[i]);
    }
  }   
  return res;
}
steamroller([1, {}, [3, [[4]]]]);


所有的tests都显示不能通过，但两者的运行结果是相同的。