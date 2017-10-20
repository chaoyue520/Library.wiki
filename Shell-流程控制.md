Shell 流程控制语句包括 `if` `for` `while` `do`。其中，while、do-while和for语句中允许使用 `break` 和 `continue` 来控制流程走向。

#### 1. 条件判断语句 if
      
      #!/bin/bash

      var=10

      if [ $var -gt 11 ] 
      then 
          echo 'greater then 11'
      elif [ $var -gt 9 ]
      then 
          echo 'greater then 9'
      else
          echo 'bingo'
      fi

##### 注释：
> 1. 注意if条件后 [ $var -gt 11 ] 内 **前 中 后** 的空格
> 2. 每条命令语句后面可以用“；”号结尾，非必选
> 3. 结尾必须加 fi

