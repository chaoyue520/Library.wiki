Hive提供三种可以改变环境变量的方法，分别是：
* 修改配置文件
* 命令行参数
* 在client进行参数声明

方法1：略

方法2：在启动Hive Cli的时候进行设置，即在命令行添加 -hiveconf param=value来设置参数，如：

      $ hive --hiveconf mapreduce.job.queuename=queue1

方法3：在已经进入到cli时进行参数声明，可以在sql中使用set关键字设定参数，如：

      hive> set mapreduce.job.queuename=queue1
      hive> set mapred.job.map.capacity = 500;
