### 使用cd和alias命令快速返回上级目录

* 使用 cd ../../../../返回四级目录，如

      $ /tmp/very/long/directory/structure/that/is/too/deep
      $ cd ../../../../
      $ /tmp/very/long/directory/structure

* 替代方法1：

      $ alias ..4= "cd ../../../../"   --退回4级目录
      $ alias ..1 = "cd .."            --退回上一级目录
      $ alias ..2 = "cd ../../"        --退回2级目录
      $ alias ..3 = "cd ../../../"     --退回3级目录

* 举个栗子

      $ cd /tmp/very/long/directory/structure/that/is/too/deep
      $ ..4 
      $ pwd
      $ /tmp/very/long/directory/structure    --等价于 cd ../../../../

* 替代方法2：

      $ alias cd..= "cd .."             --退回上一级
      $ alias cd... = "cd ../.."        --退回2级目录 ，注意 cd... 中间没有空格 
      $ alias cd....= "cd ../../.."     --退回3级目录
      $ alias cd.....="cd ../../../.."  --退回4级目录

* 举个栗子

      $ cd /tmp/very/long/directory/structure/that/is/too/deep
      $ alias cd....= "cd ../../.."    --注意cd和....之间没有空格
      $ cd....
      $ pwd
      $ /tmp/very/long/directory/structure    --等价于 cd ../../../../

### 使用cd - 命令在最近访问的两个目录之间切换

      $ cd /tmp/very/long/directory/structure/that/is/too/deep
      $ cd /tmp/subdir1/subdir2/subdir3
      $ cd -
      $ pwd
      $ /tmp/very/long/directory/structure/that/is/too/deep  --通过cd - 快速返回到上次目录下

### 使用shopt -s cdspell 自动纠正cd命令的目录名输入错误

      $ cd home/fsg/traiin   --故意输错目录名，无法进入
      bash: cd: traiin: 没有那个文件或目录
      $ shopt -s cdspell
      $ cd home/fsg/traiin   --通过上一步的设置，虽然目录名输错了，但是还是进入到了制定目录
      train      --提示已经做了修正，并进入到指定的目录中

