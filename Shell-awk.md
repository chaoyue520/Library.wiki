Shell `awk` 是一个数字处理工具，相比于 `sed` 常常作用于一整行的处理，awk则比较倾向于将一行分为数个"字段"来处理

#### 一 . 如何调用

* 命令行方式

      awk [-F field-separator] 'commands' input_file(s)

* shell脚本方式

      #!/bin/awk

#### 二 . 特殊变量

| Awk特殊变量    |  描述   
| ---------     |:-------- 
|  $number      | 表示记录的字段。比如$1表示第一个字段，$2表示第二个字段，依次类推，而$0表示整个当前行            
|  FS           | 字段分隔符
|  OFS          | 输出字段分隔符，默认为空格            
|  NF           | 表示当前记录中的字段数量              
|  NR           | 表示当前记录的编号，awk将第一个记录记为1      
|  ;       | 分号表示前边的命令执行完毕，开始执行第二个命令
| {}       | 花括号表示命令一起执行，包含一条或者多条命令


#### 三 . 举个栗子

* 分组统计

      1. 对第一列分组统计次数
      cat xxx.txt|awk -F'\t' '{a[$1]+=1}END{for(key in a) print key"\t"a[key]}' 

      2. 对最后一列分组统计次数
      cat xxx.txt|awk -F'\t' '{a[$NF]+=1}END{for(key in a) print key"\t"a[key]}'
      
      3. 以$1分组，对相应的$2列做求和统计
      cat xxx.txt|awk -F'\t' '{a[$1]=a[$1]+$2}END{for(i in a) print i "," a[i]}'

      4. 补充说明：分组计数和求和的区别在于 {a[$1]=a[$1]+1}，如果+1，表示计数，求和的话列出求和的那一列就好

* 批量添加列分隔符 `OFS`

      cat xxx.txt |  awk -F '\t' '{print $1,$2,$3}' OFS=';'

* 删除某列

      cat test_null.txt | awk '{$1="";$2="";print $0}' OFS=';'   --本质上是把第一列替换为空值，并将结果以分号;分隔打印出来