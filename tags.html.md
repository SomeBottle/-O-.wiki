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