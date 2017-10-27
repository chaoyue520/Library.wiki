FAQ

> 撤销merging

* git checkout a.file
* git reset origin/master

> 如何切回到master分支

* git checkout --detach master
* git checkout master

> 撤销操作

* git checkout -- file_name
* git checkout -- . 取消全部的操作，恢复到修改前状态