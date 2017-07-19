![](https://raw.githubusercontent.com/gth158a/experience/master/kafka/images/kafka%20architecture.png)

<b>Kafka producers</b>. Kafka can be used as a message queues or as a message bus or as a data storage system. 
you would need an application system that can write data to Kafka cluster. Such system is called as Producers. As the name suggests, they are the source or producers of messages for Kafka topics. Kafka producers publish messages as per Kafka protocols defined by the makers of Kafka.

<b>Kafka Consumers</b> reads messages from brokers.
Consumers maintains its state with the help of Zookeepers since Kafka brokers are stateless.
This design helps in scaling Kafka well. Consumer offset value is maintained by Zookeeper.
The consumer maintains how many messages have been consumed by it using partition offset. It ultimately acknowledges that message offset to Zookeeper. It means that the consumer has consumed all prior messages.

# Resources:

+ Apache Kafka - Building Data Streaming Applications. By Manish Kumar, Chanchal Singh (September 2017).
Chapter 3. Deep Dive into Kafka Producers

+ Scala: Guide for Data Science Professionals. By Pascal Bugnion, Arun Manivannan, Patrick R. Nicolas (February 2017). Chapter 7. Using Spark as an ETL tool.

---

# Multi-Broker Kafka:
[CLICK HERE](https://docs.google.com/presentation/d/1m9x38VnUdy7Yk3CEl6YCLd9lZWGvF3AVmgEV3HtExks/edit?usp=sharing) to learn more about how to set up a multi-broker Kafka cluster.  