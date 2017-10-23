Shell 流程控制语句包括 `if` `for` `while` `do`。其中，while、do-while和for语句中允许使用 `break` 和 `continue` 来控制流程走向。

#### 1. 条件判断语句 if
      
      #!/bin/bash

      var=10

      if [ $var -gt 11 ] 
      then 
          echo 'greater then 11';
      elif [ $var -gt 9 ]
      then 
          echo 'greater then 9';
      else
          echo 'bingo';
      fi

##### 注释：
> 1. 注意if条件后 [ $var -gt 11 ] 内 **前 中 后** 的空格
> 2. 每条命令语句后面可以用 `";"` 号结尾，非必选
> 3. 结尾必须加 fi

#### 2. 循环语句 while
      
      #!/bin/bash

      var=10;
      a=1;

      while [ $var -gt $a ];
      do
          echo $var
          var=$[ $var - 1 ]
      done

##### 注释：
> 1. while 后指定的test命令跟 if-then后的test命令结构一致
> 2. while语句的关键在于指定的test指令的退出状态码必须随着循环运行的命令改变，否则while循环将一直不停地循环


#### 3.1 循环语句 for
      
      1. 批量生成空白文件
      #!/bin/bash

      for name in {1..10}.txt
      do
          touch $name
      done


#### 3.2 循环语句 for
      
      #!/bin/bash