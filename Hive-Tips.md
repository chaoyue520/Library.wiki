### 如何查看hive的版本号
* 启动hive，然后运行

      >>> set hive.hwi.war.file;
      hive.hwi.war.file=lib/hive-hwi-1.1.10.war 

### hive命令的调用方式
* 执行sql语句
      >>> hive -e "show tables";
* 执行sql文件

      >>> hive -f xxx.sql
### hive命令的调用方式