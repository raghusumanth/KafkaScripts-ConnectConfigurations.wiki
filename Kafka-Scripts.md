List topics:
`kafka-topics --list --zookeeper localhost:2181`

List Specific topic: 
`kafka-topics --list --zookeeper localhost:2181 --topic newtesttopic`

Create topic:
`kafka-topics --create --zookeeper localhost:2181 --topic topicname --partitions 3 --replication-factor 1`

Describe topic:
`kafka-topics --describe --zookeeper localhost:2181 --topic newtesttopic`

Console consumer: 
`kafka-console-consumer --bootstrap-server localhost:9092 --topic testtopic --from-beginning`

Console Producer:
`kafka-console-producer --broker-list localhost:9092  --topic testtopic`

Get offset of all partitions:
* `kafka-run-class kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic  testtopic`
* `kafka-run-class kafka.tools.GetOffsetShell --broker-list localhost:9092 -topic  testtopic --time -1`

Avro Producer:
`kafka-avro-console-producer --broker-list localhost:9092 --topic testtopic --property schema.registry.url=http://localhost:8081 --property value.schema='{"type":"record","name":"PersonEvent","namespace":"com.avroschema","fields":[{"name":"id","type":"int"},{"name":"name","type":"string"},{"name":"mobilenumber","type":["null","long"],"default":null},{"name":"age","type":["null","int"],"default":null}]}'`

Avro Consumer:
`kafka-avro-console-consumer --bootstrap-server localhost:9092 --topic testtopic --property schema.registry.url=http://localhost:8081  --from-beginning` 

To check lag of a consumer group:
`kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group=person-group`

Kafka Configs Change on a particular topic:
* `kafka-topics --zookeeper localhost:2181 --alter --topic newtesttopic --config retention.ms=1`
* `kafka-topics --zookeeper localhost:2181 --alter --topic newtesttopic --config cleanup.policy=compact`
* `kafka-topics --zookeeper localhost:2181 --alter --topic newtesttopic --config cleanup.policy=delete`
* `kafka-configs --zookeeper localhost:2181 --alter --entity-type topics --entity-name testtopic --add-config retention.ms=10000000`
* `kafka-configs --zookeeper localhost:2181 --alter --entity-type topics --entity-name testavro --add-config compression.type=uncompressed`


