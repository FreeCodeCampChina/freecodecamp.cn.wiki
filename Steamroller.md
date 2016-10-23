var tempArr=[];
function steamroller(arr) {
  // I'm a steamroller, baby
  for(var i=0;i<arr.length;i++){
    if(!Array.isArray(arr[i])){
       tempArr.push(arr[i]);
       }else{
         steamroller(arr[i]);
       }
       
       
  }
  arr=tempArr;
  return arr;
}

steamroller([1, [], [3, [[4]]]]);
 
my code works well in webstorm, but can't be passed here.