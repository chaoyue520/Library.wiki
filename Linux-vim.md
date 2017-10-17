Linux `vim` 是linux系统下标准的编辑器，相当于windows下的记事本，同时 `vim` 具有程序编辑的能力，可以通过不同的字体颜色辨别语法的正确性。`vim` 具有三种模式。

* 命令模式
  * i 切换到编辑模式
  * : 切换到底线命令行模式

* 编辑模式
  * ESC键 切换到命令模式

* 底线命令模式
  * 命令以回车结束运行

* 备注
  * 如何停止vim进程

      ps aux | grep vi

      kill -9 n

  * [vim键盘操作图](http://www.runoob.com/w3cnote/all-vim-cheatsheat.html)

***
#### 命令模式常用指令

* h j k l 光标上下左右移动，默认一个字符
* ctrl + f 向下翻页
* ctrl + b 向上翻页
* ctrl + d 向下翻半页
* ctrl + u 向上翻半页
* dd 删除当前行
* yy 复制当前行
* p 粘贴到当前行的下一行
* P 粘贴到当前行的上一行
* x 删除当前光标所在处字符

***

#### 底行模式常用指令

* :w 保存
* :！ 强制执行
* :q 退出
* :wq! 强制保存并退出
* :ls 列出打开的所有文件
* /xxx 光标向后搜索第一个xxx字符串，按 n 键转到下一个匹配，按 N 键转到上一个匹配，按回车，vim会高亮所有的匹配文
* ？xxx 光标向前搜索到第一个xxx字符串，按 n 键转到下一个匹配，按 N 键转到上一个匹配，按回车，vim会高亮所有的匹配文
* :num 光标快速定位到num行
* :s/old/new/  替换当前行第一个old为new
* :s/oldnew/g 替换当前行所有old为new
* :n , $s/old/new/  从第n行到最后一行替换每一行中第一个old为new
* :n , $s/old/new/g 从第n行到最后一行替换每一行所有old为new
* :如果 n 换成 . 或者1，则表示从第1行到最后一行所有old替换为new
* :1,1s/old/new/g 第一行中所有old替换为new
* :%s/old/new/g  全部old替换为new
* :s/old/new/gc  加一个 c 参数表示替换确认，首先高亮要替换的字符，然后逐个确认替换
* :s/old/new/gi 加一个 i 参数表示在替换过程中忽略大小写
* g，i，c 三个参数可自由组合

***

#### 编辑模式常用指令