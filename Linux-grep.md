grep命令用来在文件中查找含有一些特定文本，按行搜索，只要某行有匹配内容，默认就打印出全部的匹配行。以下表为例


name    |  sex  |  sex
--------|-------|-------
Aim     | F     |  sex      
Ane     | M     |  sex         
Bob     | F     |  sex        
  


* 查找所有可以匹配关键字的内容

      $ grep idl /etc/passwd    --查看passwd文件中所有以idl开头的行
      idl:x:502:504::/home/idl:/bin/bash