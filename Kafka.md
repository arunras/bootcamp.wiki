# Install Kafka
`> brew install kafka`

path: /usr/local/Cellar/kafka

path: /usr/local/Cellar/zookeeper

# Start Servers
### 1. Start Zookeeper Server
`> zookeeper-server-start /usr/local/etc/kafka/zookeeper.properties`

Data Directory : `dataDir=/usr/local/var/lib/zookeeper`
### 2. Start Kafka Server
`> kafka-server-start /usr/local/etc/kafka/server.properties`

Data Directory : `log.dirs=/usr/local/var/lib/kafka-logs`

# Topics
### 1. Create Topics
`> kafka-topics --zookeeper 127.0.0.1:2181 --topic first_topic --create --partitions 3 --replication-factor 1`

### 2. List Topics
`> kafka-topics --zookeeper 127.0.0.1:2181 --list`

### 3. Describe Topic
`> kafka-topics --zookeeper 127.0.0.1:2181 --topic first_topic --describe`

### 4. Delete Topic
`> kafka-topics --zookeeper 127.0.0.1:2181 --topic first_topic --delete`

# Producer
### 1. Produce Message
`> kafka-console-producer --broker-list 127.0.0.1:9092 --topic first_topic`

### 2. Set Property
`> kafka-console-producer --broker-list 127.0.0.1:9092 --topic first_topic --producer-property acks=all`

### 3. New Topic
`> kafka-console-producer --broker-list 127.0.0.1:9092 --topic new_topic`

### 4. Describe New Topic
`> kafka-topics --zookeeper 127.0.0.1:2181 --topic new_topic --describe`

### 5. Change Default Properties
`> vi /usr/local/etc/kafka/server.properties`

# Consumer
### 1. Consume Stream Message
`> kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic first_topic`
### 2. Consume Message From Beginning
`> kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic first_topic --from-beginning`

# Consumer Groups
### 1. Consumeer Group
`> kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic first_topic --group my_second_app`
### 2. Consumeer Group From Beginning
`> kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic first_topic --group my_second_app --from-beginning`
### 3. List Consumer Groups
`> kafka-consumer-groups --bootstrap-server localhost:9092 --list`
### 4. Describe Group
`> kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group my_second_app`
### 5. Reset Offsets `to-earliest`
`> kafka-consumer-groups --bootstrap-server localhost:9092 --group first-group --reset-offsets --to-earliest --execute --topic first_topic`
### 6. Reset Offset `shift-by -2`
`> kafka-consumer-groups --bootstrap-server localhost:9092 --group first-group --reset-offsets --shift-by -2 --execute --topic first_topic`
