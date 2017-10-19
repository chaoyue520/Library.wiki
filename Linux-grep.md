Linux `grep` 命令用来在文件中查找含有一些特定文本，按行搜索，只要某行有匹配内容，默认就打印出全部的匹配行。最重要的，grep可以使用**正则匹配**

### 普通匹配，以下表(v1_test.txt)为例
    
      -c 只输出匹配行的个数。
      -i 不区分大小写（只适用于单字符）。
      -h 查询多文件时不显示文件名。
      -l 查询多文件时只输出包含匹配字符的文件名。
      -n 显示匹配行及行号。
      -s 不显示不存在或无匹配文本的错误信息。
      -v 显示不包含匹配文本的所有行。
      -V 显示软件版本信息

name    |  sex  |  age
--------|-------|-------
Aim     | F     |  10      
Ane     | M     |  28         
Bob     | F     |  29        
Jone     | F     |  36      
Pole     | M     |  32         
Jim     | F     |  32  

* 显示匹配行

      $ grep A v1_test.txt    ---筛选包含A的所有行
      Aim      F       10      
      Ane      M       28  

* 显示匹配行及行号

      $ grep -n A v1_test.txt    ---筛选包含A的所有行
      2：Aim      F       10      
      3：Ane      M       28  

* 查找所有不包含匹配关键字的内容

      $ grep -v 3 v1_test.txt    ---显示所有在v1_test.txt不包含3的行
      Aim      F       10      
      Ane      M       28  
      Bob      F       29 

* 有多少行包含指定的匹配内容

      $ grep -c A v1_test.txt    ---在v1_test.txt中包含A的行数
      2
      $ grep -cv A v1_test.txt    ---在v1_test.txt中不包含A的行数
      5

* 查找时忽略大小写

      $ grep -i A v1_test.txt
      name     sex     age
      Aim      F       10      
      Ane      M       28  

* 在多个文件中查找

      $ grep -c A v1_test.txt v2_test.txt     ---v1和v2是同样的内容
      v1_test.txt：2
      v2_test.txt：2

* 显示自动运行的进程

      ps -aux | grep 'auto' 

***

### 正则匹配 

      \：忽略正则表达式中特殊字符的原有含义
      ^：匹配正则表达式的开始行
      $：匹配正则表达式的结束行
      \<：从匹配正则表达式的行开始，如 '\<man'* 匹配诸如manic，man，但不匹配batman
      \>：到匹配正则表达式的行结束，如 ‘\<man\>’ 表示只匹配man，而不匹配manic等
      [ ]：单个字符
      [ - ]：范围
      。：所有的单个字符
      *：所有字符，长度可以为0，如grep man * 

