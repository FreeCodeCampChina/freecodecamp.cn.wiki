function smallestCommons(arr) {
  var tempArr=[];
        if(arr[0]<=arr[1]){
            for(var j=arr[0];j<=arr[1];j++){
                tempArr.push(j);
            }
        }
        arr=tempArr;
        var temp=0;
        for(var i=1;i<arr.length&&i<1000000;i++){
            var judge=1;
            var loopTimes=0;
               temp=arr[i-1];

            while(judge!==0&&loopTimes<20){
                loopTimes++;
                if(arr[i-1]%arr[i]===0){
                    arr[i]=arr[i-1];
                    alert(arr[i]);
                    judge=0;
                }else{alert("ok-else"+"arr[i-1]   : "+arr[i-1]+"arr[i]  : "+arr[i]);
                    arr[i-1]+=temp;
                    judge=1;
                }
            }
        }
        arr=arr[arr.length-1];
        alert(arr);
        return arr;
}


smallestCommons([1,5]);

The codes can be compiled in my webstorm, and works well.