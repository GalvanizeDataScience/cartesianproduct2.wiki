![](https://raw.githubusercontent.com/gth158a/experience/master/kafka/images/kafka%20architecture.png)

<b>Kafka producers</b>. Kafka can be used as a message queues or as a message bus or as a data storage system. 
you would need an application system that can write data to Kafka cluster. Such system is called as Producers. As the name suggests, they are the source or producers of messages for Kafka topics. Kafka producers publish messages as per Kafka protocols defined by the makers of Kafka.

<b>Kafka Consumers</b> reads messages from brokers.
Consumers maintains its state with the help of Zookeepers since Kafka brokers are stateless.
This design helps in scaling Kafka well. Consumer offset value is maintained by Zookeeper.
The consumer maintains how many messages have been consumed by it using partition offset. It ultimately acknowledges that message offset to Zookeeper. It means that the consumer has consumed all prior messages.

## Kafka producer in Scala

Start Zookeeper.
If you have installed zookeeper, start it, or run the command:     
`> bin/zookeeper-server-start.sh config/zookeeper.properties`

Start Kafka with default configuration               
`> bin/kafka-server-start.sh config/server.properties`

Create a Topic - **'plume_pollution'**        
`> bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 10 --topic plume_pollution`

To show all content in a topic (and to check the Producer is working), have the command line consumer running:
` bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic plume_pollution --from-beginning`


Package project       
`sbt assembly`
It will package compiled classes and its dependencies into a jar.

Run the Producer
The Producer is a Scala file located at `src\main\scala\KafkaBroker.Scala`
Once packaged in a JAR you can run the producer with the following arguments:
`scala cartesianproduct2-assembly-1.0.jar plume_pollution localhost:9092 48.85 2.294 1000 `
where:
+ __title:__ plume_pollution
+ __broker:__ localhost:9092
+ __latitude:__ 48.85
+ __longitude:__ 2.294
+ __sleepTime:__ 1000

> For additional information about Kafka, Plume API or Plume token check the [WIKI](https://github.com/zipfian/cartesianproduct2/wiki)

Output
If all is working, you should see the following output:
![IntelliJ Producer Output ](https://raw.githubusercontent.com/gth158a/experience/master/kafka/images/intellij_producer_output.png)
![Terminal Kafka Consumer Output ](https://raw.githubusercontent.com/gth158a/experience/master/kafka/images/kafka_consumer_output.png)

# Resources:

+ Apache Kafka - Building Data Streaming Applications. By Manish Kumar, Chanchal Singh (September 2017).
Chapter 3. Deep Dive into Kafka Producers

+ Scala: Guide for Data Science Professionals. By Pascal Bugnion, Arun Manivannan, Patrick R. Nicolas (February 2017). Chapter 7. Using Spark as an ETL tool.

---

# Multi-Broker Kafka:
[CLICK HERE](https://docs.google.com/presentation/d/1m9x38VnUdy7Yk3CEl6YCLd9lZWGvF3AVmgEV3HtExks/edit?usp=sharing) to learn more about how to set up a multi-broker Kafka cluster.  