Shell `awk` 是一个数字处理工具，相比于 `sed` 常常作用于一整行的处理，awk则比较倾向于将一行分为数个"字段"来处理

#### 一 . 如何调用

* 命令行方式

      awk [-F field-separator] 'commands' input_file(s)

* shell脚本方式

      #!/bin/awk

#### 二 . 特殊变量

| Awk特殊变量    |  描述   
| ---------     |:-------- 
|  $0       | 表示整个当前行    
|  $1 ~ $n  | 表示记录的第n个字段，字段间由FS分隔        
|  FS           | 输入字段分隔符，默认是空格
|  OFS          | 输出字段分隔符，默认为空格      
|  NF           | 当前记录中的字段个数，就是有多少列
|  NR           | 已经读出的记录数，就是行号，从1开始 ，即当前记录所在行
|  FNR | 与NR功用类似,不同的是awk每打开一个新文件,FNR便从0重新累计                  
|  ;       | 分号表示前边的命令执行完毕，开始执行第二个命令
| {  }     | 花括号表示命令一起执行，包含一条或者多条命令


#### 三 . 举个栗子

* 设置输出字段分隔符

      cat 1.txt | awk  'BEGIN{FS="\t" ; OFS=":"}{print NR,$1,$NF}'

* 获取随机数

      awk 'BEGIN{srand();fr=int(100*rand());print fr;}'

* 分组统计

      1. 对第一列分组统计次数
      cat xxx.txt|awk -F'\t' '{a[$1]+=1}END{for(key in a) print key"\t"a[key]}' 

      2. 对最后一列分组统计次数
      cat xxx.txt|awk -F'\t' '{a[$NF]+=1}END{for(key in a) print key"\t"a[key]}'
      
      3. 以$1分组，对相应的$2列做求和统计
      cat xxx.txt|awk -F'\t' '{a[$1]=a[$1]+$2}END{for(i in a) print i "," a[i]}'

      4. 对第二列进行求和
      cat xxx.txt | awk -F'\t' '{a+=$2}END{print a}'

      5. 补充说明：分组计数和求和的区别在于 {a[$1]=a[$1]+1}，如果+1，表示计数，求和的话列出求和的那一列就好

* 判断某列是否有重复值，类似于分组统计

      cat xxx.txt | awk -F ';' '{a[$2]++}END{for(i in a){print i,a[i]}}' | sort -n

* 批量添加列分隔符 `OFS`

      cat xxx.txt |  awk -F '\t' '{print $1,$2,$3}' OFS=';'

* 删除"某列"

      1. awk 是行处理工具，所谓的删除某列只是把该列替换为空值，或者干脆不打印该列即可
      cat xxx.txt | awk '{$1="";$2="";print $0}' OFS=';'   --本质上是把第一列替换为空值，并将结果以分号;分隔打印出来
  
* 打印首列(行)或者某列(行)满足一定条件的行

      1. 打印首列不为空的所有行
      cat xxx.txt | awk '$1!=""{print $0}'

      2. 打印除第一行和第二行之外的所有行
      cat xxx.txt | awk 'NR!="1" && NR!="2" {print $0}'

* 循环打印

      cat xxx.txt | awk -F ';' '{for(i=1;i<NF;i++) printf $i "\t" ; {print $i}}'

* 条件打印

      cat xxx.txt | awk -F ';' '{if(index($2,"2")>=1){print $0 "\t" 1} else {print $0 "\t"0}}'
      注释：index()函数，如果每行对应的$2数等于2，则返回1，否则返回0

* 正则匹配

      1. 第2、3列以数字1开头的行
      cat xxx.txt | awk -F ';' '$2~/^1/ && $3~/^1/ {print $0}'

      2. 筛选出现4的行
      cat xxx.txt | awk /4/  等价于  cat xxx.txt | grep 4

* 整体去重

      cat xxx.txt | awk '!a[$0]++'   等价于    cat xxx.txt | sort -u    等价于   cat xxx.txt | uniq

      注释：对于初始化的数组变量，在进行数值计算时，会赋值为0，即a[$0]=0，所以!a[$0]=!0=1，++ 表示先取值，后加1。
           当记录第一次出现时，a[$0]=0，取反就是1，表示if(1) 则输出该记录；
           当第二次出现的时候，自增加1，则a[$0]=1，取反就是0，表示if(0) 则不输出该条记录，依次类推，最终实现整体去重


* 打印从M行到N行的所有文本

      seq 100 | awk 'NR==10,NR==20'    --打印第10行到第20行文本，包含起点和终点，共计11条记录

* 行列转置

      awk '{for(i=1;i<=NF;i++){a[FNR,i]=$i}}END{for(i=1;i<=NF;i++){for(j=1;j<=FNR;j++){printf a[j,i]" "}print ""}}'