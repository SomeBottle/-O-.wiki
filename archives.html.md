### archives.html是归档的模板页面  

  ```html
  <!--Archives-->{[archives]}<!--ArchivesEnd-->   
  ```
  **归档页面**主内容，**{[archives]}** 会装载下一部分的内容↓  

  ```html
  <!--ArchiveTemplate-->{[archiveyear]} {[archiveitems]}<!--ArchiveTemplateEnd-->   
  ```
  **就归档页面渲染来说，每年是一节**，以上是一年代表的一节， **{[archiveyear]}** 是当前渲染的年份节，**{[archiveitems]}** 是这一年里的所有文章，会装载下一部分的内容↓  

  ```html
  <!--ArchiveItemTemplate-->  
  <a href="{[archiveitemlink]}" title="{[archiveitemtitle]}">{[archiveitemtitle]}</a><div class="post-time">  
  <span class="date">{[archiveitemdate]}</span>  
  <!--ArchiveItemTemplateEnd-->   
  ```
  **这是一节中的一项**，**{[archiveitemlink]}** 是这一项的链接，**{[archiveitemtitle]}** 是这一项的标题，**{[archiveitemdate]}** 是这一项的日期（xxxx-xx-xx）  

  