## Single Node-Multiple Brokers Configuration

Before moving on to the multiple brokers cluster setup, first start your ZooKeeper server.

Create Multiple Kafka Brokers − We have one Kafka broker instance already in con-fig/server.properties. Now we need multiple broker instances, so copy the existing server.properties file into two new config files and rename it as server-one.properties and server-two.properties. 
so three properties
server.properties
server-one.properties
server-two.properties

Then edit both new files and assign the following changes 

_**config/server-one.properties**_

``# The id of the broker. This must be set to a unique integer for each broker.``

``broker.id=1``

``listeners=PLAINTEXT://:9093``

``log.dirs=/tmp/kafka-logs-1``

_**config/server-two.properties**_

``# The id of the broker. This must be set to a unique integer for each broker.``

``broker.id=2``

``listeners=PLAINTEXT://:9094``

``log.dirs=/tmp/kafka-logs-2``



****Start Multiple Brokers****
 
After all the changes have been made on three servers then open three new terminals to start each broker one by one.

``Broker1``

``bin/kafka-server-start.sh config/server.properties``

``Broker2``

``bin/kafka-server-start.sh config/server-one.properties``

``Broker3``

``bin/kafka-server-start.sh config/server-two.properties``

