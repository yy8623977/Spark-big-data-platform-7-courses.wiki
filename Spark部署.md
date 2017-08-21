### Spark是什么  
- 1.speed  &ensp;  2.easy of use  &ensp;  3.generality:SQL、streaming、Mlib、Graphx
- **cluster managers**:YARN、Mesos、AWS、Spark Standalone  &ensp;  **data sources**:HDFS、S3、Cassandra、Hana、JDBC、Local
- **Your program**:JVM/Python  &ensp;  **Spark driver**:RDD graph、Scheduler、Block tracker、Shuffle tracker
- **Spark excutor**:Task threads、Block manager  &ensp;&ensp;  HDFS、Hbase....  
  
### Spark有什么 
**能做什么:**:Batch、Interactive、Streaming
**Spark Core**:Hadoop数据-->RDD空间(MAP、union、join、GroupBy)(广播变量)(累加器)(输入算子、转换算子、缓存算子、行动算子) 
&ensp;  scala集合数据集、scala标题类型  

**Spark的优点**:
1. 内存计算  
2. 支持DAG图的分布式并行计算框架,减少多次计算中间结果IO开销
3. 提供Cache机制来支持多次迭代计算或者数据分享,减少IO开销
4. RDD之间维护了血统关系,一旦RDD fail掉了,能通过父RDD自动重建,保护了容错性
5. 移动计算而非移动数据,RDD Partition可以就近读取分布式文件系统中的数据块倒各个节点内存中进行计算
6. 使用多线程池模型来减少task启动开销
7. shuffle过程中避免不必要的sort操作
8. 采用容错的、高可伸缩性的akka作为通讯框架  
  
 **Spark SQL**  
支持的数据结构:SchemaRDD、python、scala、java、HIVEQL、HBASE、mongdb、SAPVERTIC、oracle、SQL-92、Parquet、JSON....  
1. 引入了新的RDD类型SchemaRDD,可以像传统数据库定义表一样来定义SchemaRDD,SchemaRDD由定义了列数据类型的行对象构成  
2. SchemaRDD可以从RDD转换过来,也可以从Paraquet文件读入,也可以使用HiveQL从Hive中获取  
3. 在应用程序中可以混合使用不同来源的数据,如可以将来自Hive的数据和来自SQL的数据进行join操作  
4. 内嵌catalyst优化器对用户查询语句进行自动优化,后续提供JDBC/ODBC server  
  
**Spark Streaming**  
1. 将流式计算分解成一系列短小的批处理作业
2. 将失败或者执行较慢的任务在其它节点上并行执行
3. 较强的容错能力(基于RDD继承关系Lineage)
4. 使用和RDD一样的语义  
Kafka、Flume、FDFS、ZeroMQ、Twitter-->Spark Streaming-->HDFS、Databases、Dashboards  
  
**MLbase/MLlib**  
1. ML 0ptimizer优化器会选择最适合的已经实现好了的机器学习算法和相关参数
2. MLI是一个进行特征提取和高级ML编程抽象的算法实现的API或平台
3. MLlib基于Spark的底层分布式机器学习库,可以不断的扩充算法
4. MLRuntime基于Spark计算框架,将Spark的分布式计算应用倒机器学习领域 
Typical Data Analysis Workflow:Obtain/Load Raw Data(Spark,MLI)-->Data Exploration(Spark,MLI)-->Feature Extraction(MLI)-->  
Learning(MLI,MLlib)-->Evaluation(MLI)-->Deployment(scala)  
  
**GraphX**  
1. 定义了一个弹性分布式属性图,每个顶点和边都带有属性的定向多重图
2. 引入三种核心RDD:Vertices、Edges、Triplets
3. 开放了一组基本操作(如subgraph、joinVertices、and mapReduceTriplets)
4. 不断的扩展图形算法和图形构建工具来简化图分析工作  
  
**BlinkDB Architecture**
1. 通过采样,建立并维护一组多维度样本
2. 查询进来时,选择合适的样本来运行查询  
  
**SparkR**
1. 提供了Spark中弹性分布式数据集(RDD)的API,用户可以在集群上通过R shell交互性的运行Spark job
2. 支持序化闭包功能,可以将用户定义函数中所用到的变量自动序化发送到集群中其它机器上
3. SparkR还可以很容易地调用R开发包,只需要在集群上执行操作前用includePackage读取R开发包就可以了,当然集群上要安装R开发包  
  
