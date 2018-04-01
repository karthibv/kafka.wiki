Welcome to the kafka wiki!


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

