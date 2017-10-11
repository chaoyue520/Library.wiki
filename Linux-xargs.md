Linux `xargs` 可以去一个命令的输出作为另一个命令的参数

### 举个栗子

* 获取目录下所有以.txt结尾的文件，如果只用find命令，结果只是匹配的文件，通过xargs参数，结合ls命令，可以展示明细信息

      $ find /home/fsg/jiwenchao -name "*.txt" | xargs ls -l

