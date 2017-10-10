### 创建表 ###

      >>> create table if not exists table_name 
          (col_1 string
          ,col_2 string 
          ,col_3 string) 
          ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'   --列分隔
          STORED as TEXTFILE                               --文本型数据

### 重命名表名 ###
      >>> alter table table_old rename to table_new

### 删除表 ###
      >>> drop table if exists table_name

### 重命名列名 ###
      >>> alter table table_name CHANGE col_old_name col_new_name column_type;

