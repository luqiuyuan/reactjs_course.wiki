在做前端开发的时候，我们经常需要手动修改数据库中的数据，从而让前端呈现出某种我们需要的状态。下面的步骤是连接heroku上的PostgreSQL数据库的方法。

1. 下载pgAdmin客户端。[下载地址](https://www.pgadmin.org/)

2. 下载安装好了之后，打开pgAdmin客户端。pgAdmin客户端是一个浏览器程序，所以它会在浏览器中被打开。

3. 在左边栏用鼠标右键点击Servers，在弹出菜单中点击Create -> Server。
![](https://ibin.co/4Yi09RLTPPOv.png)

4. 弹出的对话框中，我们首先需要给数据库起个名字，这个名字可以随便起。
![](https://ibin.co/4Yi0VbjGrsqj.png)

5. 点击对话框中的Connection标签。在这里，我们需要填写数据库的地址、数据库名、用户名和密码。但这些信息，我们并不知道，但是可以在heroku中查看。
![](https://ibin.co/4Yi0kuFPg4uL.png)

6. 进行heroku上我们创建的服务器，点击Reousrces标签，并点击Heroku Postgres这个数据库。
![](https://ibin.co/4Yi15CUDK2ju.png)

7. 打开的新页面就是我们PostgreSQL数据库的管理页面，我们可以在这里找到数据库的地址、数据库名、用户名和密码。具体做法是点击Settings标签，然后点击View Credentials按钮。
![](https://ibin.co/4Yi1LR4r2TAs.png)

8. 在展开的信息中找到下图所示的四种信息。
![](https://ibin.co/4Yi1WMafcOQA.png)

9. 把这些信息填到pgAdmin相应的输入框中，另外记得要给Save password这一项打上勾，不然之后每次连接数据库都要输入密码。
![](https://ibin.co/4Yi1jmxobyT9.png)

10. 到这里，我们已经填好了数据库的基本信息。不过为了让pgAdmin只显示我们的数据库，而不显示同一主机上的其它用户的数据库，我们需要在额外填写一项。具体做法是点击Advanced标签，在DB restriction一栏，填写我们的数据库名称。完成之后点击Save。
![](https://ibin.co/4Yi1wacd0PbC.png)

11. 至此，我们已经把数据库添加到pgAdmin客户端中了。至于如何使用pgAdmin，学习难度并不大，在这里就不做详述了。建议大家自己摸索一下。