### 使用cd和alias命令快速返回上级目录

* 使用 ../../../../返回四级目录，如

      $ /tmp/very/long/directory/structure/that/is/too/deep
      $ cd ../../../../
      $ /tmp/very/long/directory/structure

* 替代 cd ../../../../方法返回四级目录

      $ alias ..4= "cd ../../../../"   --退回4级目录
      $ alias ..1 = "cd .."            --退回上一级目录
      $ alias ..2 = "cd ../../"        --退回2级目录
      $ alias ..3 = "cd ../../../"     --退回3级目录

* 举个栗子

      $ cd /tmp/very/long/directory/structure/that/is/too/deep
      $ ..4 
      $ pwd
      $ /tmp/very/long/directory/structure    --等价于 cd ../../../../

