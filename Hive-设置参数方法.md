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


### 利用**SET**关键字设置环境变量
      hive> SET hive.cli.print.header=true; // 打印列名，true应该小些
      hive> SET hive.cli.print.row.to.vertical=true; // 开启行转列功能, 前提必须开启打印列名功能，true应该小些
      hive> SET hive.cli.print.row.to.vertical.num=1; // 设置每行显示的列数
      hive> SET hive.map.aggr=true;   --设置这个属性为 true 来提高聚合的性能
      hive> SET hive.exec.mode.local.auto=true;--本地执行大批量小作业，尽量采用本地执行模式
      hive> SET hive.map.aggr=true; -- 设置为true可以提高hive的聚合性能
      hive> SET hive.exec.mode.local.auto=true; --尝试使用本地模式操作，适合数据量小的情况


