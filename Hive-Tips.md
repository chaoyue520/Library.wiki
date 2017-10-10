### 如何查看hive的版本号
* 启动hive，然后运行

      >>> set hive.hwi.war.file;
      hive.hwi.war.file=lib/hive-hwi-1.1.10.war 

### hive命令的调用方式
* 执行sql语句

      >>> hive -e "show tables";

* 执行sql文件

      >>> hive -f xxx.sql

### 展示明细：

      >>> show tables;
      >>> show databases;
      >>> show functions;
      >>> show table '.*s'     按照正则表达式显示表
      >>> show partitions table_name

### 函数描述

      >>> desc function year：描述函数year
      >>> desc function extended year：详细描述函数year

### 表描述：

      >>> desc table_name：描述表table_name
      >>> desc extended table_name：详细描述表table_name，如存储位置等
      >>> desc formatted table_name：功能如上，可读性更强

### 正则匹配：

      >>> show databases like 'h.*'：列举所有有h开头的库
      >>> show tables 'test.*'

### hive查看本地文件：
      >>> !ls /home/fsg/jiwenchao：通过hive交互窗口直接查看inpath路径文件列表

### hive查看本地文件：

      