万里之行于足下，这个页面将<del>详细地</del>陈述一遍部署过程~  

### 预备工作  
创建博客**前台**所在的仓库，记得勾选**创建README**，分支为默认的```main```，这个仓库先留着不动哈

![](https://s2.ax1x.com/2020/02/16/3pbR3j.png)  

### 关键时刻   
进入你要托管博客的Github账户的**Settings**->**Developer settings**->**Personal access tokens**，点击**Generate new token**，勾选```repo```的权限节点，点击**Generate token**创建token。  

![](https://s2.ax1x.com/2020/02/16/39i074.png)  
![](https://s2.ax1x.com/2020/02/16/39FADU.png)   

### 喝杯茶，稍憩片刻☕  

1. 准备好上述内容后，访问：
[https://dod.xbottle.top/](https://dod.xbottle.top/)  
（这个是基于本仓库的GithubPages服务的，请放心食用~）  
这就是博客后台。  

    ![image](https://user-images.githubusercontent.com/12976469/161366700-8a33d7fd-3f9c-49c0-b2b6-4a7d2225aedf.png)  

    根据提示操作。到了有**密码与token**字样的表单处，分别输入：
    * 上面申请的```Personal Token```
    * 你自己登录后台的密码（这个密码**只会用于加密上面的```Personal Token```**，加密后的字串会储存在你的浏览器中，每次只有正确输入密码后才能取出token从而通过身份验证）  
    
    点击```→```提交。

2. 填入托管博客的仓库名（就是上面预备工作中创建的仓库）
    
   ![image](https://user-images.githubusercontent.com/12976469/161366862-f650ce09-9a21-44c6-9dec-4ef5e75e9ca8.png)

   这个仓库一定要在```Personal Token```对应的用户的名下。

3. 接下来会询问你**是否初始化**。（那当然是确定咯！）  

4. 初始化完毕，进入后台

5. 对站点进行**简单配置**，详见文档[管理|后台的使用](https://github.com/SomeBottle/-O-/wiki/%E7%AE%A1%E7%90%86%7C%E5%90%8E%E5%8F%B0%E7%9A%84%E4%BD%BF%E7%94%A8)  

6. [配置站点名](https://github.com/SomeBottle/-O-#mainjson%E5%8F%AF%E9%85%8D%E7%BD%AE%E9%A1%B9)  

   - **请务必第一时间配置**

7. 开始<del>高雅♂地</del>撰写吧！ 

### PS：
* 要发布第一篇文章才有首页显示，归档和标签页需要在后台自助生成（点击[O_o?按钮](https://github.com/SomeBottle/-O-/wiki/%E7%AE%A1%E7%90%86%7C%E5%90%8E%E5%8F%B0%E7%9A%84%E4%BD%BF%E7%94%A8))  
* ```标签页/归档页```需要在后台[手动创建](https://github.com/SomeBottle/-O-/wiki/%E7%AE%A1%E7%90%86%7C%E5%90%8E%E5%8F%B0%E7%9A%84%E4%BD%BF%E7%94%A8)  
* 如果忘记了你自己设置的密码，你可以故意输错，程序会直接清空本地加密存储的密码。亦可以**清除当前网页数据**来进行重置，在PC端的浏览器中可以在开发者工具的Application-LocalStorage选项里删除键**secretcode**  