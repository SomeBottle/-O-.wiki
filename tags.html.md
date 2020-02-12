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
  <!--TagListTemplate-->
  <span>{[tagcurrent]}</span>
  <ul style='padding-left:0px;'>{[taglist]}</ul>
  <!--TagListTemplateEnd-->
```  
**{[tagcurrent]}** 是当前指定的标签名字，**{[taglist]}** 会装载下一部分的内容↓  

```html
  <!--TagListItemTemplate-->
  <li><a class='taglink' href='{[taglistitemlink]}'>{[taglistitemtitle]}</a></li><!--日期：{[taglistitemdate]}-->
  <!--TagListItemTemplateEnd-->
```
**{[taglistitemlink]}** 是当前标签下**某一篇文章（某一项）**的链接.同理**{[taglistitemtitle]}** 是其链接，**{[taglistitemdate]}** 是其日期(xxxx-xx-xx)  