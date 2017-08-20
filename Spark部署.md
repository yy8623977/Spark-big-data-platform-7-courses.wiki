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
支持的数据结构:SchemaRDD、python、scala、java、HIVEQL、SQL-92、Parquet、JSON....