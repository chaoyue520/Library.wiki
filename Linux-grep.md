grep命令用来在文件中查找含有一些特定文本，按行搜索，只要某行有匹配内容，默认就打印出全部的匹配行。**以下表(v1_test.txt)为例**

***
name    |  sex  |  age
--------|-------|-------
Aim     | F     |  10      
Ane     | M     |  28         
Bob     | F     |  29        
Jone     | F     |  36      
Pole     | M     |  32         
Jim     | F     |  32  
***

* 查找所有可以匹配关键字的内容
      $ grep A v1_test.txt    ---筛选包含A的所有行
      Aim      F       10      
      Ane      M       28  

* 查找所有可以匹配关键字的内容
      $ grep A v1_test.txt    ---筛选包含A的所有行
      Aim      F       10      
      Ane      M       28  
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

