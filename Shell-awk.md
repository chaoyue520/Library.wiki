Shell `awk` 是一个数字处理工具，相比于 `sed` 常常作用于一整行的处理，awk则比较倾向于将一行分为数个"字段"来处理

#### 1. 如何调用

* 命令行方式

      awk [-F field-separator] 'commands' input_file(s)

* shell脚本方式

      #!/bin/awk