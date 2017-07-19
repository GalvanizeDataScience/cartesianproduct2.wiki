# Spark Streaming
Spark Streaming is used in the "cartesian-kafka_spark" subproject to create the Cassandra table "plume.pollution_data_by_geo".

Within the subproject, the code "SparkStreaming.scala" does the following:
1. Queries "plume.geodatadictionary" and loads into a Map "geoB".  This map contains city and country information for each latitude/longitude.  
2. Streams data from Kafka topic "plume_pollution" into Spark Streaming.
3. Uses "geoB" to add city and country information to the streaming data.
4. Writes the streaming data to Cassandra "plume.pollution_data_by_geo".

You can [CLICK HERE](https://storage.googleapis.com/cartesianproduct2assets/SparkStreaming.pdf) to learn more about Spark Streaming and Structured Streaming, and walk through an example of the code used in this project.