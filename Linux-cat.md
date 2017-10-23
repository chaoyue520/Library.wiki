Linux `cat` 用于读取、显示和拼接文件内容。


### 举个栗子

* 删除连续的空白行

      cat -s xxx.txt

* 显示行号

      1. 显示行号，包括空白行
      cat -n xxx.txt

      2. 显示非空白行的行号
      cat -n -b xxx.txt

* 清空xxx.txt文件

      cat /dev/null > xxx.txt