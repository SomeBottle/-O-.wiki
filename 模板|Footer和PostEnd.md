### 在看这个之前，请务必去README看模板特殊占位.  
* {(Footer:)}可以放在```post.otp.html```里，可以利用{(:PostEnd)}和{(Footer:)}在加载**页面**的时候剔除评论框.示例如下：    
```html
{(Post)}
<div class="autopagerize_page_element">
	<div class="content">
		<div class="post-page">
			<div class="post animated fadeInDown">
				<div class="post-title">
					<h3><a>{[posttitle]}</a></h3>
				</div>
				<div class="post-content">
					{[postcontent]}
				</div>
				<div class="post-footer">
					<div class="meta">
						<div class="info">
							<i class="fa fa-sun-o"></i><span class="date">{[postdate]}</span><i class="fa fa-tag"></i>
							{[posttags]}
							<!--<a href='#' class='taglink'>日常</a>-->
						</div>
					</div>
					{(:PostEnd)}
					<!--Comment-->
                    <div class='comments'>{[comments]}</div>
					{(Footer:)}
				</div>
			</div>
		</div>
	</div>
</div>
<script>PJAX.autoprevent();PJAX.sel('container');PJAX.start();</script>
{(PageType)}{[pagetype]}{(PageTypeEnd)}
```
如示例所示，评论框被夹在postend和footer之间.在加载**文章**时一切正常，但是加载**页面**时，comment部分会自动去掉.  
