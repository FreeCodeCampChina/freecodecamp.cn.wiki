非常感谢你能在万千GitHub项目中发现这里，如果你也喜欢这个项目，不要忘记给我们点赞（Star）哦。

如果想知道项目的每一步进展，可以关注（Watch）我们哦。

如果想贡献代码，提交PR，可以新建一个属于自己的分支（Fork）哦。

欢迎你来到freecodecamp中文社区。

function where(arr, num) {
  // Find my place in this sorted array.
	   arr.push(num);arr.sort(function(a, b){
	   	return a - b >= 0;
	   });
	   //console.log(arr.indexOf(num)); 
	   return arr.indexOf(num);
}

where([10, 20, 30, 40, 50], 35) 应该返回 3. //编译不通过,显示返回值是2
where([10, 20, 30, 40, 50], 30) 应该返回 2. 
where([40, 60], 50) 应该返回 1. //编译不通过显示返回值是5
where([3, 10, 5], 3) 应该返回 0. 
where([5, 3, 20, 3], 5) 应该返回 2.//编译不通过
where([2, 20, 10], 19) 应该返回 2. //编译不通过
where([2, 5, 10], 15) 应该返回 3.
应该很简单的问题.....
这是为什么?我在网页查看返回的值有9个,但是本地只显示5个?