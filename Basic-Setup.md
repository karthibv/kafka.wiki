Please ensure you have java installed in your system before starting below steps

### 1) Setup the Kafka
[Download the kafka](https://www.apache.org/dyn/closer.cgi?path=/kafka/) latest release and un-tar it. 

Example : version 2.11
> tar -xzf kafka_2.11-1.1.0.tgz
> cd kafka_2.11-1.1.0

you can see the following files and folders under kafka_2.11
> libs > bin > site-docs > config > logs > NOTICE > LICENSE

### 2) Start the Kafka Server
Kafka uses ZooKeeper so you need to first start a ZooKeeper server 

./bin/zookeeper-server-start.sh config/zookeeper.properties
[2018-04-01 09:58:36,758] INFO Reading configuration from: config/zookeeper.properties (org.apache.zookeeper.server.quorum.QuorumPeerConfig)
...
[2018-04-01 09:58:36,909] INFO tickTime set to 3000 (org.apache.zookeeper.server.ZooKeeperServer)
[2018-04-01 09:58:36,909] INFO minSessionTimeout set to -1 (org.apache.zookeeper.server.ZooKeeperServer)
[2018-04-01 09:58:36,909] INFO maxSessionTimeout set to -1 (org.apache.zookeeper.server.ZooKeeperServer)
[2018-04-01 09:58:36,933] INFO binding to port 0.0.0.0/0.0.0.0:2181 (org.apache.zookeeper.server.NIOServerCnxnFactory)

now start the kafka server

./bin/kafka-server-start.sh config/server.properties 

[2018-04-01 10:00:39,469] INFO KafkaConfig values: 
...
[2018-04-01 10:00:40,664] WARN No meta.properties file under dir /tmp/kafka-logs/meta.properties (kafka.server.BrokerMetadataCheckpoint)
[2018-04-01 10:00:40,686] INFO Kafka version : 1.0.1 (org.apache.kafka.common.utils.AppInfoParser)
[2018-04-01 10:00:40,687] INFO Kafka commitId : c0518aa65f25317e (org.apache.kafka.common.utils.AppInfoParser)
[2018-04-01 10:00:40,689] INFO [KafkaServer id=0] started (kafka.server.KafkaServer)


### 3) Create a topic
Let's create a topic named "helloworld" with a single partition and only one replica:

./bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic helloworld 

Created topic "helloworld".

the following logs can see in zookeeper and kafka server startup terminal

zookeeper server logs:

[2018-04-01 10:04:15,939] INFO Got user-level KeeperException when processing sessionid:0x1627eed809a0000 type:create cxid:0x57 zxid:0x24 txntype:-1 reqpath:n/a Error Path:/brokers/topics/helloworld/partitions/0 Error:KeeperErrorCode = NoNode for /brokers/topics/helloworld/partitions/0 (org.apache.zookeeper.server.PrepRequestProcessor)
[2018-04-01 10:04:15,940] INFO Got user-level KeeperException when processing sessionid:0x1627eed809a0000 type:create cxid:0x58 zxid:0x25 txntype:-1 reqpath:n/a Error Path:/brokers/topics/helloworld/partitions Error:KeeperErrorCode = NoNode for /brokers/topics/helloworld/partitions (org.apache.zookeeper.server.PrepRequestProcessor)

kafka server logs:

[2018-04-01 10:04:16,007] INFO Loading producer state from offset 0 for partition helloworld-0 with message format version 2 (kafka.log.Log)
[2018-04-01 10:04:16,013] INFO Completed load of log helloworld-0 with 1 log segments, log start offset 0 and log end offset 0 in 29 ms (kafka.log.Log)
[2018-04-01 10:04:16,016] INFO Created log for partition [helloworld,0] in /tmp/kafka-logs with properties {compression.type -> producer, message.format.version -> 1.0-IV0, file.delete.delay.ms -> 60000, max.message.bytes -> 1000012, min.compaction.lag.ms -> 0, message.timestamp.type -> CreateTime, min.insync.replicas -> 1, segment.jitter.ms -> 0, preallocate -> false, min.cleanable.dirty.ratio -> 0.5, index.interval.bytes -> 4096, unclean.leader.election.enable -> false, retention.bytes -> -1, delete.retention.ms -> 86400000, cleanup.policy -> [delete], flush.ms -> 9223372036854775807, segment.ms -> 604800000, segment.bytes -> 1073741824, retention.ms -> 604800000, message.timestamp.difference.max.ms -> 9223372036854775807, segment.index.bytes -> 10485760, flush.messages -> 9223372036854775807}. (kafka.log.LogManager)
[2018-04-01 10:04:16,018] INFO [Partition helloworld-0 broker=0] No checkpointed highwatermark is found for partition helloworld-0 (kafka.cluster.Partition)
[2018-04-01 10:04:16,021] INFO Replica loaded for partition helloworld-0 with initial high watermark 0 (kafka.cluster.Replica)
[2018-04-01 10:04:16,023] INFO [Partition helloworld-0 broker=0] helloworld-0 starts at Leader Epoch 0 from offset 0. Previous Leader Epoch was: -1 (kafka.cluster.Partition)

We can now see that topic if we run the list topic command:
./bin/kafka-topics.sh --list --zookeeper localhost:2181

helloworld


### 4) Send some messages via topic to kafka cluster/server

Kafka comes with a command line client that will take input from a file or from standard input and send it out as messages to the Kafka cluster. By default, each line will be sent as a separate message.

Run the producer and then type a few messages into the console to send to the server.


./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic helloworld
>hi kafka

>how messages are sending?

### 5) Start a consumer
Kafka also has a command line consumer that will dump out messages to standard output.


./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic helloworld  --from-beginning
hi kafka

how messages are sending?

If you have each of the above commands running in a different terminal then you should now be able to type messages into the producer terminal and see them appear in the consumer terminal.


