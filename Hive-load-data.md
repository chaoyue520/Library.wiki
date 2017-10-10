### 通过Hive创建表之后，往表中加载数据 ###
      >>> load data local inpath 'file_path' overwrite into table table_name;

* load 将数据文件移动到hive表对应的位置
* local 即本地
* overwrite 是否以覆盖原始表的方式加载数据，可选
* 直接into,不加overwrite 表示追加，而非覆盖

### 举个栗子 ###
      >>> load data local inpath '/home/ac_class_holmes_var_v2.txt' overwrite into table test.ac_class_holmes_vars_0619;  