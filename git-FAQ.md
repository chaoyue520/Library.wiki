FAQ

> Q : 如何切回到master分支

      git checkout --detach master
      git checkout master

> Q : 撤销操作

      git diff file_name : 查看不同之处
      git checkout -- file_name
      git checkout -- . 取消全部的操作，恢复到修改前状态

> Q : 最后git push的时候出现hint错误。原因是本地分支落后于远程分支

* 首先查看差异
      
      git fetch origin master
      git diff origin/master   --fetch之后查看不同之处，然后考虑是否merge在一起

* 合并远程分支到本地

      git merge origin/master 
      git commit -am 'xxx'

      git pull 相当于 git fetch + git merge  (安全期间，用git fetch比较妥当)

* 最后再push
      
      git push




