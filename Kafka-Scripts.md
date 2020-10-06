### Kafka Topic Related Commands:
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
* `kafka-configs --zookeeper localhost:2181 --alter --entity-type topics --entity-name testavro --remove-config retention.ms`
* `kafka-topics --zookeeper localhost:2181 --alter --topic testtopic --config retention.ms=43200000 --config cleanup.policy=delete`

Print all fields of Kafka topic: `kafka-console-consumer --bootstrap-server localhost:9092 --topic testtopic --property print.key=true --property print.value=true --property print.timestamp=true --from-beginning`

Reset offsets of Consumer group:
`kafka-consumer-groups --bootstrap-server localhost:9092  --group person-group --reset-offsets --to-latest --execute --topic testtopic`

Search for specific key or value in kafka message: `kafka-console-consumer --bootstrap-server localhost:9092 --topic testtopic --from-beginning --property print.key=true --property print.value=true --from-beginning | grep stringtosearch`



### SchemaRegistry:
Register Schema for topic key: `curl -X POST -i -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"schema": "{\"type\": \"string\"}"}' http://localhost:8081/subjects/topicname-key/versions `

Register Schema for topic value: curl -X POST -i -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"schema": "{\"type\": \"string\"}"}' http://localhost:8081/subjects/topicname-value/versions

Get all subjects to which schema is posted: ` curl -X GET -i -H "Content-Type: application/vnd.schemaregistry.v1+json" http://localhost:8081/subjects`

List all schema versions registered under a subject: `curl -X GET -i -H "Content-Type: application/vnd.schemaregistry.v1+json" http://localhost:8081/subjects/topicname-value/versions`

Fetch a schema by globally unique id: `curl -X GET -i -H "Content-Type: application/vnd.schemaregistry.v1+json" http://localhost:8081/schemas/ids/1`

Fetch a schema by its version id: `curl -X GET -i -H "Content-Type: application/vnd.schemaregistry.v1+json" http://localhost:8081/subjects/topicname-value/versions/1`

Fetch the most recently registered schema under subject: `curl -X GET -i -H "Content-Type: application/vnd.schemaregistry.v1+json" http://localhost:8081/subjects/topicname-value/versions/latest ` 

Check whether a schema has been registered under subject: `curl -X POST -i -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"schema": "{\"type\": \"string\"}"}' http://localhost:8081/subjects/topicname-value`

Test compatibility of a schema with the latest schema under subject:
`curl -X POST -i -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"schema": "{\"type\": \"string\"}"}' http://localhost:8081/compatibility/subjects/testtopic-value/versions/latest`

Get top level config: `curl -X GET -i -H "Content-Type: application/vnd.schemaregistry.v1+json" http://localhost:8081/config`

Update compatibility requirements globally: `curl -X PUT -i -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"compatibility": "NONE"}' http://localhost:8081/config`

Update compatibility requirements under the subject: `curl -X PUT -i -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"compatibility": "BACKWARD"}' http://localhost:8081/config`

Delete Schema on a subject:




