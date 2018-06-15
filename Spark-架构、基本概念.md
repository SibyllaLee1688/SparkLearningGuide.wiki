使用pyspark进行数据分析的过程中，遇到了OOM(内存溢出)的问题，采用修改配置、优化算子等手段但是问题并没有解决，因此决定全面了解一下spark架构，资源配置等问题。
首先找到了一篇文章对spark有了一个[概览](https://www.sigmoid.com/apache-spark-internals/)：介绍了job, stage, task, DAG, Executor, Driver, Master, Slave等概念，然后从解释器，DAG Scheduler，Task Manager ，worker四个层次介绍了spark的工作过程

其次，找到了一篇[spark性能优化指南](https://tech.meituan.com/spark-tuning-basic.html)：先从编程角度优化原则，然后介绍了spark job运行原理，最后介绍了资源参数调优

然后，查看spark官网提供的[监控指南](https://spark.apache.org/docs/latest/monitoring.html)
[Spark单机配置](https://spark.apache.org/docs/latest/spark-standalone.html#Executors Scheduling)
