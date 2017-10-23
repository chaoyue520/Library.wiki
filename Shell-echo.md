Shell `echo` 用于在终端打印结果。默认情况下，`echo` 每次调用后会添加一个换行符。另一个可用于终端打印的命令是 `printf`

#### 1. 实现方法
* 双引号 `""` ：echo "Hello , World !"
* 单引号 `''` ：echo 'Hello , World !'
* 无引号直接打印 ：echo Hello , World !

#### 2. 区别

* 使用不带引号的 `echo` 时，没法在所有显示的文本中使用分号(;)，因为分号在Bash shell中被用作命令界定符。
      
      echo hello;hello  --echo hello 被视为一个命令，第二个hello则被视为另一个命令 

* 变量替换在单引号中无效

#### 3. 实操

* 生成一个从1到10的数字列表或字母列表

      echo {1..10}  --数字列表
      echo {a..z}   --字母列表


