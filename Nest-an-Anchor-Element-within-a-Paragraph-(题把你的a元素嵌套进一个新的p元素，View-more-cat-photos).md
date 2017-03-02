任务：把你的a元素嵌套进一个新的p元素（紧邻已有的h2元素之后），让段落的文本为View more cat photos，但是其中仅cat photos是一个链接，其余的是普通文本。

# 解决方法  
说真的，这题一点也不难，只要认真读一下右面的源码就好了。
写成下面就可以通过了
```HTML
<p>View more <a href="http://www.freecatphotoapp.com">cat photos</a></p>
```

但是我看各位学生出现的问题在于，这个页面本来就给了你一个
```HTML
<a href="http://www.freecatphotoapp.com">cat photos</a>
```
你在这个原有条件上修改就好了，不要再去添加，也注意一定不要重复多于一个```<a>```就可以了
