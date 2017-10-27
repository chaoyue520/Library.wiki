### Install

* Windows：[下载](https://git-scm.com/)并安装 git bash 软件包，实现命令行操作。git --version
* Mac：自带 terminal 终端

>  Q : Git安装完之后，并不会对电脑里的文件夹进行版本控制，那么怎么才能实现Git对某个文件夹进行版本控制呢？

### Git 入门

* git init
  * 初始化 git 仓库，相当于告诉git，要对该文件夹进行版本控制
    * Tips1 : 目的是初始化一个Git仓库。Git对该文件夹进行版本控制的信息就储存在隐藏文件.git/中。
    * Tips2 : 如果 .git/ 生成，即说明该项目文件夹已是一个Git仓库
    * Tips3 : 只是这个仓库还是空的，文件并没有被追踪
  * 生成 .git/ 文件

> Q : 怎么知道文件是否被追踪呢？

* git status : 查看项目文件状态，所谓状态的改变，指的就是文件在不同分区的移动

> Q : 为了更好理解状态的概念，需要了解一下git的分区的概念，git有哪些分区呢？

### Git 文件状态和层级结构

* Git中文件的4种状态

  * untracked：未被追踪
  * committed: 已提交的
  * modified: 表示工作区修改了某个文件还没有添加到缓存区
  * staged: 表示工作区修改的文件添加到了缓存区还没有提交到版本库

* Git的3+1层结构
  
  * working directory：工作区（隶属本地）
    * git add : 通过 git add 命令将本地文件添加到暂存区
    * git status：判断工作区是否还有文件未被提交
  * staging index：暂存区（隶属本地）
    * git commit -m 命令将暂存区文件一次性添加到版本库
    * git log：查看每次提交的明细
  * repository：版本库（隶属本地） 
    * git remote add origin _URL_

  * 远程仓库
    * git push -u origin master

### Git 文件提交


* git add 
  * git add filename：将文件添加到暂存区
  * git add . ：将工作目录下所有文件批量添加到暂存区

* git commit
  * git commit -m : 将暂存区的文件提交到版本库
  * git commit -am : 跳过git add添加到暂存区命令，直接将工作区所有已跟踪的文件提交到版本库

* git log : 查看提交的信息，包括提交人，提交时间信息

* git remote add origin _URL_: 添加远程主机URL

* git push : 
  * git push origin master : 将本地的 `master` 分支推送到 `origin` 主机的 `master` 分支
  * git push -u origin master : 同上，同时将 `origin` 作为默认主机，后续就可以不加任何参数使用 `git push` 命令了

> Q : 如果文件上传有误需要删除，该怎么操作呢？

### Git 文件删除

* 方法1：
  * 手动删除工作区目标文件，通过 git status 查看工作区文件状态
  * git status : 查看缓存区文件状态
  * git commit -m 'hehe' : 删除版本库中的文件
  * git push : 远程更新

* 方法2：
  * git rm xxx.txt : 同时删除工作区和缓存区文件
  * 补充：git rm xxx.txt --cache 可删除不小心提交到缓存区的文件，而相应的工作区的文件保留
  * git status : 确认目标文件状态
  * git commit -m 'delete file' : 同步删除操作到远程分支
  * git push : 提交分支


> Q : 如果有大量文件即不打算删除，又不打算上传到版本库，该怎么操作呢？

### Git 忽略文件

* 在项目文件夹中建立一个./gitignore文件 : touch ./gitignore

* 编辑 ./gitignore ，如忽略所有以md结尾的文件，即以 md 结尾的文件并不会被添加到缓存区

      *md 
      ./gitignore

* 验证 : 通过 git status 查看目标文件是否被纳入版本控制

### Git log

* git log --oneline : 汇总每次提交信息，默认情况下，展示commit的id和commit信息的第一行
* git log -3 : 查看最近3次的提交
* git log -1 -p : 查看最近一次提交的文件

### Git help文档

* git help add : 自动跳转到 add 命令描述的文档
* git help help : 查看help命令的使用方法

***

#### 备注1 : 当工作区的文件被修改后(考虑是撤销还是重新提交)

* git checkout -- file_name : 撤销修改，文件内容回复到修改前状态
* git add file_name : 提交修改后的文件到缓存区

#### 备注2 : 当远程文件被修改后(考虑是否合并)

* git fetch origin master
* git merge origin/master 
* git push -u origin master


#### 备注3 : 流程图

![git](http://blog.csdn.net/xiaoputao0903/article/details/23912561)

***

### 其他学习资源

* [资源_1](http://www.runoob.com/git/git-basic-operations.html)
* [资源_2](https://git-scm.com/docs)
* [资源_3](http://www.runoob.com/manual/github-git-cheat-sheet.pdf)