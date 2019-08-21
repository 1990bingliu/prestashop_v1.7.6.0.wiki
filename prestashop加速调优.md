### 问题1-google字体库问题

因为加载了font.googleapi.com和map.googleapi.com的一些数据，你想办法屏蔽掉就会快很多了。

本地临时解决方案，修改hosts
```
127.0.0.1 font.googleapi.com
127.0.0.1 map.googleapi.com
```


长久的解决方案

fonts.googleapis.com 加载慢，现在的 fonts.useso.com 也慢(甚至用不了)，所以就从google上扒下来，把css和字体文件都放到本地
```
加载方式

@import url("https://fonts.googleapis.com/css?family=Open+Sans:300,400,600,700");
@import url("https://fonts.googleapis.com/css?family=Roboto:400,300,500,700");

改为本地加载
@import url("googleapis-fonts/Open+Sans.css");
@import url("googleapis-fonts/Roboto.css");
```


因为wordpress对 google maps api的调用，会导致访问资源速度奇慢。解决方法如下：
```
1、用sublime text3 查找主题当中的google，找出来之后，能改的改，能删的删；
2、如果是http://fonts.googleapi.com导致，可以使用360的google api库，http://useso.com 来解决。
3、或是在wp插件里找cancel google font 的插件。
4、Web 项目的话，把 http://maps.googleapis.com/maps/api/js
换成 http://ditu.google.cn/maps/api/js就可以了。
```