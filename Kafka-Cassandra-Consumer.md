The base Kakfa Cassandra consumer is located in the subproject kafka_cassandra within the file KafkaCassandra.scala. The purpose of this consumer is to read from the pollution data stream and then add the raw pollution data into a Cassandra table.

The consumer works as follows:

1. Polls the plume_pollution kafka topic and receives an array of JSON strings that represent the pollution data for various latitude/longitude pairs at various timestamps.

2. Parses the JSON string into the proper datatypes using Scala extractors.

3. Builds a Cassandra CQL query using the parsed data and executes it on the Cassandra cluster.