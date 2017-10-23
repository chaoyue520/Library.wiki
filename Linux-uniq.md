Linux `uniq` 用于删除重复内容，从给定输入中找出唯一的列，也可以用来找出输入中出现的重复行

### 举个栗子

* 只显示唯一的行。

      sort xxx.txt | uniq  等价于 sort xxx.txt | uniq -u

* 统计各行在文件中出现的次数

      sort xxx.txt | uniq -c 

* 找出重复的行
  
      sort xxx.txt | uniq -d 