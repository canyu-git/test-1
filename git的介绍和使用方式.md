# Git——分布式版本管理系统



# 摘要

***

[视频教学演示链接][https://www.bilibili.com/video/BV19u411y7je/?spm_id_from=trigger_reload&vd_source=b6c665e1cc34127af7e3c8a5b24df029]

[长文说明][https://zhuanlan.zhihu.com/p/369486197]

[保姆级别教程][https://www.bilibili.com/video/BV1s3411g7PS/?spm_id_from=333.880.my_history.page.click&vd_source=b6c665e1cc34127af7e3c8a5b24df029]



理论&技术的一些概念

Math理论：oringin源头、path路径

EECS技术：code代码、file文件、folder文件夹

Git技术：repo仓库、branch分支



工作目录					缓存区						指针				某个分支					|仓库

working dir				storage					HEAD	--->	 branch						|repo

​					add						commit												pull			|

​				--------->					---------->											---------->			|

​					添加						提交													 推送				|

​	 							

==实际应用价值：==

1 版本恢复——有

对误删的文件进行恢复，

从无回到有【失而复得】【备份操作】【冗余设计】

2 核对更正——好

查看此前何人于何时、何处，

对某个文件或者文件的内容所做修改【变更】【改动】后留存的==信息==【变动信息】【痕迹】

便于后续项目受阻时的更正【执果溯因】【滞后校正】



==单人使用：==

**1 行为描述**【现象】

单向操作：

​		把数据从本地仓库搬运到远端仓库，所谓的UP

​				流程：add添加->commit提交->push推送“上”

​		把数据从远端仓库搬运到本地仓库，所谓的download“下”【指事造字法】

​				方式：clone克隆、pull拉取

**2 定性分析**【感性】

单向操作的目的在于保证两个库里面文件内容和层级结构的一致性【同步】【类似于网盘】

**3 定量分析** 【理性】

存量、变量、增量	

增加操作		向rom里面写数据

删除操作		把rom的数据归零

修改操作		对rom存储器里的各个bit位的值做更改

同步操作		fetch 和 merge（获取与合并）使用 git pull origin master【所谓的拉取】

​						使远端仓库的.git文件夹和本地仓库的.git文件夹里的内容保持一致【git技术层面】



==多人合作：==项目分包

**1 两个概念**

repo：远端仓库和本地仓库

branch：主干和分支 

**2 常用命令**

1. 查看仓库内的分支状态

	```bash
	git branch
	```

2. 切换到所需的分支

	```bash 
	git checkout a
	```
3. 把远端分支拉到本地仓库内

	```bash
	git pull origin master
	```

4. 把本地分支合并到主干	#把a分支合并到主干master

	```bash
	git merge a
	```



最终的目的其实就在于推进项目进度【打工】明确权责关系【背锅】

时间就是金钱？？？效率就是生命？？？



关键词：开源、建仓、UP、同步、变动信息、版本恢复、工作流、图论、拓扑



****

# 目录



[toc]

# 一、Git介绍：什么是Git技术？有哪些基于该技术的应用程序？



## 1.1 Git技术史

开源、Linux



## 1.2 Git技术及其配套应用程序

**与该技术相配套的软件：**

​		vs code、chrome、edge

**基于git的软件：**

1. 系统层面的插件程序：git、git-lfs

2. 浏览器上的WEB前端：github

3. 电脑桌面的应用程序：github-desktop、gitkraken（图形界面）【实现git操作的可视化】

   

## 1.3 认知github界面各个内容的含义

为了大家进一步了解和使用 GitHub，我们一起来看看 GitHub 的常用术语，也可以说是基本概念：

**Repository**：简称Repo，可以理解为“仓库”，我们的项目就存放在仓库之中。也就是说，如果我们想要建立项目，就得先建立仓库；有多个项目，就建立多个仓库。【集合】

**Issues**：可以理解为“问题”，举一个简单的例子，如果我们开源一个项目，如果别人看了我们的项目，并且发现了bug，或者感觉那个地方有待改进，他就可以给我们提出Issue，等我们把Issues解决之后，就可以把这些Issues关闭；反之，我们也可以给他人提出Issue。【找茬】

**Star**：可以理解为“点赞”，当我们感觉某一个项目做的比较好之后，就可以为这个项目点赞，而且我们点赞过的项目，都会保存到我们的Star之中，方便我们随时查看。在 GitHub 之中，如果一个项目的点星数能够超百，那么说明这个项目已经很不错了。【收藏】

**Fork**：可以理解为“拉分支”，如果我们对某一个项目比较感兴趣，并且想在此基础之上开发新的功能，这时我们就可以Fork这个项目，这表示复制一个完成相同的项目到我们的 GitHub 账号之中，而且独立于原项目。之后，我们就可以在自己复制的项目中进行开发了。【引流】

**Pull Request**：可以理解为“提交请求”，此功能是建立在Fork之上的，如果我们Fork了一个项目，对其进行了修改，而且感觉修改的还不错，我们就可以对原项目的==拥有者==提出一个Pull请求，等其对我们的请求审核，并且通过审核之后，就可以把我们修改过的内容合并到原项目之中，这时我们就成了该项目的贡献者。【申请】

**Merge：**可以理解为“合并”，如果别人Fork了我们的项目，对其进行了修改，并且提出了Pull请求，这时我们就可以对这个Pull请求进行审核。如果这个Pull请求的内容满足我们的要求，并且跟我们原有的项目没有冲突的话，就可以将其合并到我们的项目之中。当然，是否进行合并，由我们决定。【归流】

**Watch：**可以理解为“观察”，如果我们Watch了一个项目，之后，如果这个项目有了任何更新，我们都会在第一时候收到该项目的更新通知。【聚焦】

**Gist：**如果我们没有项目可以开源或者只是单纯的想分享一些代码片段的话，我们就可以选择Gist。不过说心里话，如果不翻墙的话，Gist并不好用。【分享】



# 二、git的一些基础命令操作

## 大前提——下载和安装软件

下载git

安装git

检查git是否安装好	输入命令：git version回车



## 小前提——创建文件夹

方式一：在本地创建一个项目文件夹，而后使用==git技术手段==把	*项目文件夹*	转换为	*仓库文件夹*

方式二：在浏览器中web前端界面的github平台上创建一个仓库



## 2.1 如何使用命令行？

**开启cmd窗口**【初代程序员直接看到的界面】

1. 实体快捷键：win加R

2. 在运行栏目中输入cmd 回车

3. 在cmd窗口，输入盘符、回车、输入cd、输入空格、输入项目文件夹的存储路径	#直接cd到项目目录



## 2.2 配置全局环境

换而言之，类似于摆好象棋盘上各个棋子的位置，摆棋子。【共性】

配置git		git config --global user.name ‘github-JIONGHONG’

​					git config --global user.email "ljh5213142023@163.com"

检查配置	git config -l



## 2.3 关联本地仓库与远端仓库

从本地去关联远端仓库（通信）【握手】	

输入命令：git remote add origin加远端仓库的地址链接

例如：git remote add origin https://github.com/github-JIONGHONG/new-repo-1.git



## 2.4 关于repo仓库的命令操作

**第1个命令：git status**	

#常用，查看仓库的状态

​	

**第2个命令：git init**	

初始化本地仓库 

#目的是把文件夹变为仓库

#在文件浏览器里头可以实际直观到的提示信息，即仓库文件夹下会生成一个名为.git的隐藏文件夹



**第3个命令：git add** 

把文件添加到仓库

git add 加文件名	#具体的某个文件

空格.						#代表所有文件



**第4个命令：git commit -m “first commit”**

把文件提交到仓库						“描述文件”



**第5个命令：git log**

打印仓库日志



## 2.5 关于branch分支的命令操作

**第6个命令：git branch**

查看仓库的分支状况

#master 表示现在位于主干



**第7个命令：git checkout**

切换到某个分支

例如：

git checkout a				#切换到名为a的分支

git checkout -b b			#创建并且切换到b分支



**第8个命令：git merge**

合并操作

输入git merge a命令，把a分支合并到master主干



**第9个命令：git branch -d & git branch -D**

输入git branch -d a 命令	#删除a分支

如果a分支的代码没有合并到主干

​		输入git branch -D 命令	#可以强制删除



**第10个命令：git tag**

为分支添加标签

例如：

输入git tag v1.0命令

而后输入git tag即可查看标签记录

继续输入git checkout v1.0即可切换到该标签下的代码状态



推送到远端

git push -u origin master





# 三、使用加密算法SSH完成git和github的绑定



SSH（安全外壳协议）

检查本机是否安装好ssh，在git bash 界面内输入命令：ssh回车



## 第一步：生成ssh-key

ssh-key:一个密钥，一个公钥

输入命令：ssh-keygen -t rsa 和 三次回车

![image-20231118134024190](../my repo-1/img/image-20231118134024190.png)

生成密钥id_rsa和公钥id_rsa.pub 两个隐藏文件



默认生成在以下目录：

Linux 系统：~/.ssh

Mac 系统：~/.ssh

Windows 系统：C:\Documents and Settings\username\\.ssh

例如：我的Windows 10 ：C:\Users\123\.ssh



## 第二步：授权绑定

在github平台找到并点击项目仓库



点击第一栏目的setting按钮

![image-20231118134734547](../my repo-1/img/image-20231118134734547.png)

在上图的左下角的Security栏目内点击密钥选项卡

在key栏目中提交公钥即id_rsa.pub文件的内容

![image-20231118134910768](../my repo-1/img/image-20231118134910768.png)

点击上方图片的Add SSH key按钮以确认。

## 第三步：验证测试

在本地的git bash命令行界面输入ssh -T git@github.com

![image-20231118135355839](../my repo-1/img/image-20231118135355839.png)

输入命令：yes回车。



# 四、通过git上传CODE代码到github平台



## 4.1 两个主要命令

push：该单词直译过来就是“推”的意思，如果我们本地的代码有了更新，为了保持本地与远程的代码同步，我们就需要把本地的代码推到远程的仓库，代码示例：

```text
git push origin master
```

pull：该单词直译过来就是“拉”的意思，如果我们远程仓库的代码有了更新，同样为了保持本地与远程的代码同步，我们就需要把远程的代码拉到本地，代码示例：

```text
git pull origin master
```

此外，在之前我们讲到过pull request，在这里，估计大家就能更好的理解了，它表示：如果我们fork了别人的项目（或者说代码），并对其进行了修改，想要把我们的代码合并到原始项目（或者说原始代码）中，我们就需要提交一个pull request，让原作者把我们的代码拉到 ta 的项目中，至少对于 ta 来说，我们都是属于远程端的。

一般情况下，我们在push操作之前都会先进行pull操作，这样不容易造成冲突。



## 4.2 提交代码时的两种情况



### **第一种：本地没有 Git 仓库**

这时我们就可以直接将远端仓库clone到本地。

通过clone命令创建的本地仓库，其本身就是一个 Git 仓库了，不用我们再进行init初始化操作啦，而且==自动关联==远端仓库。我们只需要在这个仓库进行修改或者添加等操作，然后commit即可。

在GitHub上的某个项目找到地址链接并复制到粘贴板。

在本地项目仓库下，打开git bash命令行界面



输入命令：git clone空格加地址链接

​		例如：git clone https://github.com/github-JIONGHONG/new-repo-1.git



向本地仓库添加文件后

流程：

输入命令：git status 查看本地仓库的状态

​		假设git bash界面的提示信息显示有文件没有被追踪

​				那就输入命令：git add，添加文件

输入命令：git commit，提交文件

输入命令：git log ，查看仓库日志

再次输入命令：git status，再次查看本地仓库状态

输入命令：git push origin master，推送到远程仓库的主分支



补充：在第一次向远程仓库提交代码的时候，需要输入账号及密码进行验证。



### **第二种：本地有 Git 仓库，并且我们已经进行了多次commit操作**

1. 首先，建仓，在文件夹管理器内创建并命名一个仓库

2. 其次，配置，进入该仓库，打开git bash 命令行界面，完成初始化操作

​			输入命令：git init

3. 再次，握手，关联远程仓库

​			输入命令：git remote add origin

​			例如：git remote add origin https://github.com/github-JIONGHONG/new-repo-1.git

4. 接着，加料，假设我在本地仓库添加好了文件

​			输入命令：git add

​			输入命令：git commit

5. 而后，拉取，把远端的仓库的文件拉到本地

​			输入命令：git pull origin master

6. 最后，推送，把本地仓库内的文件推到远端

​			输入命令：git push origin master

做完如上操作后，便同步好了远程仓库和本地仓库



### 小结

一般来说，我们习惯性将远程仓库命名为origin，

不过在需要==关联==多个远端仓库的时候，就需要我们再取别的名字啦！



**最后，再强调一遍：**

在我们向远端仓库提交代码的时候，

一定要==先==进行pull操作，==而后==进行push操作，

防止本地仓库与远程仓库不同步导致冲突的问题，

尤其是第二种提交代码的情况，很容易就出现问题。



# 五，使用git-LFS上传UP大文件Large File Storage

所谓的大文件即数据量大于100Mb的文件。



## 5.1 打开命令行界面

在cmd命令界面里

#键入d:回车

#键入cd	空格	和复制好的路径，三样东西

就可以在这个存储路径下面进行上传文件的操作



## 5.2 初始化一个仓库

git init 							  #创建本地仓库环境   



## 5.3 安装好lfs拓展插件

git lfs install 					#安装大文件上传应用



## 5.4 追踪仓库内的大文件

git lfs track * 					#追踪将要上传的大文件，*表示路径下的所有文件 



## 5.5 上传仓库内的属性文件

**依次完成添加、提交、通信、推送四个命令操作**

git add .gitattributes 		#添加属性文件(要先添加属性文件而后添加目标大文件，不然有可能失败) 

git commit -m "pre" 		 #提交属性文件的说明 

git remote add origin	https://github.com/github-JIONGHONG/ljh	#关联本地仓库和远端仓库

git push origin master 	#推送属性文件 【cmd窗口开始显示加载进度】【在本地生成一个属性文件】



## 5.6 上传仓库内的大文件

**依次完成添加、提交、推送三个命令操作**

git add * 											#添加要上传的大文件，*表示路径下的所有文件

git commit -m "Git LFS commit" 	#添加大文件上传的说明 

git push origin master 					#上传大文件						【等待一些时间】



