Sum All Numbers in a Range中要求返回两个数字和数字之间的数字的和,我所得出的最后的值都是一值得但是确是显示失败.
我的代码如下

```var sum = 0;
function sumAll(arr) {
  var lis = arr.sort(function (x,y) {
    return Number(x) >Number(y);
  });
  var max = lis.pop();
  var min = lis.pop();
  for(var i=min ;i<=max;i++) {
    sum +=i;
  }
  return sum;
  }
  
  sumAll([10, 5]);
```