### loading.otp.html是在进行pjax换页时的加载浮页。值得注意的是，loading.otp.html不支持在template.json内配置，请不要修改文件名.  
* 从-O- **1.8版本**开始，loading页面支持详细的配置.  

#### 配置json  
```html
<loadset style='display:none'>
{
	"animations": {
		"in": {
			"id:loading": "loadshow"
		},
		"out": {
			"id:loading": "loadhide"
		}
	},
	"listening":"id:loading"
}
</loadset>
```  
以上是默认的loading页面内的配置块，主要内容是json形式.  
* animations对象内的**in**和**out**分别代表加载页面时loading浮页的**显示动画**和**离开动画**  
* 在in和out对象内，你可以对多个元素进行配置，但注意，在in内**配置过的元素在out也要对应有**.  
* "id:loading"是一个简陋的元素选择器，代表针对id为loading的元素进行操作。另外支持的方式还有**class:xxx**和**tag:xxx**，分别对应```getElementsByClassName```和```getElementsByTagName```    
* 在元素选择器之后的"loadshow","loadhide"则是对应动画播放的时候元素**附上的class**，这样可以轻松自定义动画.  
* "listening"项是指**被动画监听器所监听的元素**，当这个元素的**显示动画**或者**离开动画**进行完毕时，页面会进行下一步处理.**建议和默认的loading.otp.html一样，把loading浮层用一个大\<div>包裹起来，在listening这里设置监听这个\<div>**  
* **注意**，```listening```项只支持用```id```对元素id进行选择。  

#### 巧用css3  
```css
.loading{
	position:fixed;
	z-index:200;
	width:100%;
	height:100%;
	margin:0 auto;
	background-color:#FFFFFF;
}
#loadingpic{
	position:fixed;
	margin:0 auto;
	left:50%;
	top:50%;
	transform:translate(-50%,-50%);
}
@keyframes loadin{
   0% {
     opacity:0;
   }
   100%{
     z-index:200;
     opacity:1;
   }
}
@keyframes loadout{
   0% {
     opacity:1;
   }
   100%{
     z-index:-1;
     opacity:0;
   }
}
.loadshow{
    animation:loadin 0.5s ease forwards;
}
.loadhide{
    animation:loadout 0.5s ease forwards;
}
```  
如何设置动画呢？了解一下css3 animation相关知识，你可以轻松定制如上的加载动画.  

接下来，我们上手试试**在默认loading.otp.html**的基础上，加个小加载动画.  
```html
<div class='loading' id='loading'><img src='./loadingcloth.gif' id='loadingpic'></img><div id='loadkk'></div></div>
```
1. 首先，我们加入了```<div id='loadkk'></div>```这一个小块，**并设置了id:loadkk**. 👆  

```css
#loadkk{
width:50px;height:60px;background-color:green;
position:absolute;
}
```
2. 接下来，我们对这个玩意进行初步的样式设定，就整成原谅色好了！ 👆   

```css
@keyframes loadkin{
   0% {
     left:0;
   }
   100%{
     left:50%;
   }
}
@keyframes loadkout{
   0% {
     left:50%;
   }
   100%{
     left:100%;
   }
}
```
3. 其次，我们用@keyframes规定一下方块随着显示/消失的动画.依照预期，小绿块应该会从左边飞到屏幕中间再飞走. 👆   

```css
.loadkmovein{
    animation:loadkin 0.5s ease forwards;
}
.loadkmoveout{
    animation:loadkout 0.5s ease forwards;
}
```
4. 这之后，我们再配置一下animation，并为对应的class设置这些动画  👆  

```html
<loadset style='display:none'>
{
	"animations": {
		"in": {
			"id:loading": "loadshow",
			"id:loadkk": "loadkmovein"
		},
		"out": {
			"id:loading": "loadhide",
			"id:loadkk": "loadkmoveout"
		}
	},
	"listening":"id:loading"
}
</loadset>
```
5. 最后，我们分别在"in"和"out"动画中加入对应的元素和样式对应的class，大功告成！👆    

**按照预期，加载开始时，绿色小块从屏幕左方飞入然后停留，直至页面加载完之后往右方飞走**  
![](https://wx2.sinaimg.cn/mw2000/ed039e1fgy1gzebsx2quyg20z50k50yr.gif)  

