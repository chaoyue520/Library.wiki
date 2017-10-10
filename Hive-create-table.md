### 创建表 ###

      >>> create table if not exists table_name (col_1 string,col_2 string) 
          ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t' 
### 重命名 ###
      >>> alter table table_old rename to table_new

### 删除表 ###
      >>> drop table if exists table_name


