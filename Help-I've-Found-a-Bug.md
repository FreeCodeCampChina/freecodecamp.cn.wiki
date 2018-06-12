# 求助，我发现了一个bug。

#  Return Largest Numbers in Arrays  这个板块

function largestOfFour(arr) {
  // 请把你的代码写在这里
  //第一步判断数组元素个数
  
  for(var i=0;i<arr.length;i++){
    for(var j=1;j<arr[i].length;j++){
      if(arr[i][j-1]>arr[i][j]){
        arr[i][j]= arr[i][j-1];
      }
      arr[i]=arr[i][j];
    }
  }
  //第二部循环取出每个数组的元素并且比较数组元素大小
  
  return arr;
}

largestOfFour([[13, 27, 18, 26], [4, 5, 1, 3], [32, 35, 37, 39], [1000, 1001, 857, 1]]);


我的解决方法完全可以解决但是 不给通过