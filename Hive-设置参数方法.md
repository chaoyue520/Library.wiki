Hive提供三种可以改变环境变量的方法，分别是：
* 修改配置文件
* 命令行参数
* 在client进行参数声明

### 方法1：
略

### 方法2：
在启动Hive Cli的时候进行设置，即在命令行添加 -hiveconf param=value来设置参数，如：

      $ hive --hiveconf mapreduce.job.queuename=queue1

### 方法3：
在已经进入到cli时进行参数声明，可以在sql中使用set关键字设定参数，如：

      hive> set mapreduce.job.queuename=queue1
      hive> set mapred.job.map.capacity = 500;

方法3也能达到方法2的效果，区别就是这种配置对本次会话有效，下次启动需要重新配置；在HQL中使用 **SET** 关键字还可以查看配置的值，如下

      hive> set mapred.job.map.capacity;
      mapred.job.map.capacity=100

### 特别注意
上述三种方法的优先级依次**递增**，即参数声明覆盖命令行参数，命令行参数覆盖配置文件设定


### 利用**SET**关键字设置环境变量

* 打印列名，true应该小些

      hive> SET hive.cli.print.header=true; 

* 开启行转列功能, 前提必须开启打印列名功能，true应该小些

      hive> SET hive.cli.print.row.to.vertical=true; 

* 设置每行显示的列数

      hive> SET hive.cli.print.row.to.vertical.num=1; 

* 设置这个属性为 true 来提高聚合的性能

      hive> SET hive.map.aggr=true;

* 本地执行大批量小作业，尽量采用本地执行模式

      hive> SET hive.exec.mode.local.auto=true; 

* 提高任务优先级

      hive> SET mapred.job.priority=HIGH;

* 如果任务已经启动，如何调高优先级

      hadoop  job -set-priority job_20170508140814_68340 HIGH

* 打印表头

      hive> set hive.cli.print.header=true;
