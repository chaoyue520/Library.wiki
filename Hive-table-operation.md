### 创建表 ###

      hive> create table if not exists table_name 
            (col_1 string
            ,col_2 string 
            ,col_3 string) 
            ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'   --列分隔
            STORED as TEXTFILE                               --文本型数据

### 修改表： ###

### 删除表 ###




### 重命名表名 ###
      hive> alter table table_old rename to table_new

### 删除表 ###
      hive> drop table if exists table_name

### 其他操作：重命名列名 ###
      hive> alter table table_name CHANGE col_old_name col_new_name column_type;

### 复制表，拷贝一张已经存在的表的模式，而无需拷贝数据
      hive> CREATE TABLE IF NOT EXISTS test.table_name_v1 LIKE test.table_name_v2
