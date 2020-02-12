### tags.html是标签页的模板页面  
倒杯茶，慢慢看吧~  

```html
  <!--Tags-->{[tags]}<!--TagsEnd-->  
```
**标签页面**主内容，**{[tags]}** 会装载下面**几部分**内容：  

### Case1 全部标签  
```html
  <!--TagItemTemplate-->
  [<a href='{[tagitemlink]}' class='itemlink'>{[tagitemtitle]}</a>]
  <!--TagItemTemplateEnd-->
```
**直接访问**标签页时，默认显示所有标签，由以上部分你可以充分自定义**每个标签项**的样式.  
**{[tagitemlink]}** 是每个标签的链接，**{[tagitemtitle]}** 是每个标签的名字  

### Case2 特定标签下的文章  
```html

```  