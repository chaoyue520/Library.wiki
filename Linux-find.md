Linux `find` 命令用来在指定目录(路径)下查找文件，可进行多条件查询

### 语法

      find 路径 约束条件

### 约束条件
      
      -name:指定字符串作为寻找文件或目录的范本样式
      -size:查找符合指定文件大小的文件
      -mtime:查找在指定时间被修改过的文件或目录，单位以24小时计算
      -mmin:同上，单位以分钟计算
      -type:根据文件类型进行搜索;类型参数，f表示普通文件，d表示目录


### 举个栗子

* 在指定路径下查找以.txt结尾的文件名

      $ find /home/fsg/jiwenchao -name "*.txt"

* 在指定路径下查找所有文件名包含xxx的文件

      $ find /home/fsg/jiwenchao -name "*xxx*"

* 列出指定路劲下系统中所有大于1000M的文件

      $ find /home/fsg/jiwenchao -type f -size +1000M

* 
    
      $ find /home/fsg/jiwenchao -mtime +2    --指最近2天内被修改过的文件