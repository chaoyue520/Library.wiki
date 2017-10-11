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
      Aim     | F     |  10      
      Ane     | M     |  28  