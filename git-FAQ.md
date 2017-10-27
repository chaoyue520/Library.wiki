FAQ

> 撤销merging

* git checkout a.file
* git reset origin/master

> 如何切回到master分支

* git checkout --detach master
* git checkout master

> 撤销操作

* git diff file_name : 查看不同之处
* git checkout -- file_name
* git checkout -- . 取消全部的操作，恢复到修改前状态


> 最后git push的时候出现hint错误。原因是本地分支落后于远程分支

* 首先查看差异
      
      git fetch origini master
      git diff  origini/master

* 合并远程分支到本地

      git merge origin/master
      git commit -am 'merged origin/master'

* 最后再push
      
      git push


