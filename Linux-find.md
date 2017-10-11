Linux `find` 命令用来在指定目录(路径)下查找文件，可进行多条件查询

### 语法

      find 路径 约束条件

### 约束条件
      
      -name:指定字符串作为寻找文件或目录的范本样式
      -size:查找符合指定文件大小的文件
      -mtime:查找在指定时间被修改过的文件或目录，单位以24小时计算
      -mmin:同上，单位以分钟计算
      -type:根据文件类型进行搜索;类型参数，f表示普通文件，d表示目录
      -atime:查找在指定时间曾被访问过的文件或目录；单位以天计
      -amin：同上，单位以分钟计
      -exec(执行指令)：假定find指令的回传值为True，就执行该指令
      -ok：同上，区别是-ok会给出提示，判断是否执行相应的操作


### 举个栗子

* 在指定路径下查找以.txt结尾的文件名

      $ find /home/fsg/jiwenchao -name "*.txt"

* 在指定路径下查找所有文件名包含xxx的文件

      $ find /home/fsg/jiwenchao -name "*xxx*"

* 列出指定路劲下系统中所有大于1000M的文件

      $ find /home/fsg/jiwenchao -type f -size +1000M

* 列出最近修改的文件
    
      $ find /home/fsg/jiwenchao -mtime +2    --指最近2天内被修改过的文件

* 向下最大深度限制为3
    
      $ find /home/fsg/jiwenchao -type f -maxdepth 3     

***

Linux文件系统每个文件都有三个时间戳

* **访问时间**(-atime/天,-amin/分钟)：用户最近一次访问的时间
* **修改时间**(-mtime/天,-mmin/分钟)：文件最后一次修改时间
* **变化时间**(-ctime/天,-cmin/分钟)：文件数据元（例如权限）最后一次修改时间

搜索最近7天方访问过的文件

      $ fing /home/fsg/jiwenchao -type f -atime -7     

搜索恰好在7天前访问过的文件

      $ fing /home/fsg/jiwenchao -type f -atime 7 

搜索访问时间超过10分钟的文件

      $ fing /home/fsg/jiwenchao -type f -amin +10 

***
文件大小单元：
* b--512字节
* c--字节
* w--2字节
* k--千字节
* M--兆字节
* G--千兆字节

搜索大于10KB的文件

      $ find /home/fsg/jiwenchao -type f -size +10k

列举所有长度为0的文件

      $ find /home/fsg/jiwenchao -empty

***
借助 `-exec` 选项与其他命令结合使用

* 查找当前目录下所有以.txt结尾的文件，并删除

      $ find /home/fsg/jiwenchao -name "*.txt" -exec rm {} \;
      $ find /home/fsg/jiwenchao -name "*.txt" -exec rm {} \;  --同上，区别是 -ok 会给出提示，是否执行相应操作 