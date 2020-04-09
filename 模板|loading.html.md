### loading.html是在进行pjax换页时的加载浮页。值得注意的是，loading.html不支持在template.json内配置，请不要修改文件名.  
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
* "id:loading"是一个简陋的元素选择器，代表针对id为loading的元素进行操作。另外支持的方式还有**class:xxx**和**tag:xxx**  
* 在元素选择器之后的"loadshow","loadhide"则是对应动画播放的时候元素**附上的class**，这样可以轻松自定义动画.  
* "listening"项是指**被动画监听器所监听的元素**，当这个元素的**显示动画**或者**离开动画**进行完毕时，页面会进行下一步处理.**建议和默认的loading.html一样，把loading浮层用一个大\<div>包裹起来，在listening这里设置监听这个\<div>**  

