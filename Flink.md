### Flink简介


### Flink简单上手
##### pom引入
flink-java
flink-streaming-java_2.12

##### 批处理
```java
ExecutionEnvironment env = ExecutionEnvironment.getExecutionEnviornment();

String inputPath = "..."
DataSet<String> inputDataSet = env.readTextFile(inputPath);

DataSet resultSet = inputDataSet.flatMap(new MyFlatMapper).groupBy(0).sum(1);//按照第一个字段group by，第二个字段sum
```
作为一个批次来处理

##### 流处理
```
StreamExecutionEnvironment

DataStream

flatMap
```
来一个处理一个