万里之行于足下，这个页面将<del>详细地</del>陈述一遍部署过程~  

### 部署示例视频  
有视频演示大家应该更能看懂一点：  
https://github.com/SomeBottle/-O-/issues/5  

### 预备工作  
1.创建博客**前台**所在的仓库，记得勾选**创建README**，分支为默认的```main```，这个仓库先留着不动哈（**PS：开博客建议用小号**）  

![](https://s2.ax1x.com/2020/02/16/3pbR3j.png)  

2.找一个支持静态页面的网站服务器。什么？！近在咫尺————Github Pages/Coding Pages.  

3.接下来你可以从**Releases**内下载最新释放版本的zip包，将内容提交到**上述网站服务器**中.  

4.后台初始化的时候不会提交loading的图片，你需要**手动将loadingcloth.gif**上传到博客仓库. 

### 关键时刻   
5.进入你要搭建博客的github账户的**settings**->**Developer settings**->**Personal access tokens**，点击**Generate new token**，勾选repo的权限节点，点击**Generate token**创建token。  

![](https://s2.ax1x.com/2020/02/16/39i074.png)  
![](https://s2.ax1x.com/2020/02/16/39FADU.png)   

### 喝杯茶，稍憩片刻☕  
6.配置好上述网站服务器，访问网站，也就是博客后台，根据提示操作。到了有**配置token**字样的地方输入**自己的密码**，token则输入之前获得的personaltoken，提交，接下来会询问你是否初始化。（那当然是确定咯！）  

7.初始化完毕，进入后台，开始<del>高雅♂地</del>撰写吧！  

### PS：
* 要发布第一篇文章才有首页显示，归档和标签页需要在后台自助生成（点击O_o?按钮)  
* 如果忘记了你自己设置的密码，你可以**清除当前网页数据**来重置，在PC端的浏览器可以在开发者工具的Application-LocalStorage选项里删除键**secretcode**  