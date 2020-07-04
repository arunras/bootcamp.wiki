### 1. Start Zookeeper Server
`> zookeeper-server-start /usr/local/etc/kafka/zookeeper.properties`
### 2. Start Kafka Server
`> kafka-server-start /usr/local/etc/kafka/server.properties`
### 3. Data Directory
`> dataDir=/usr/local/var/lib/zookeeper`

`> log.dirs=/usr/local/var/lib/kafka-logs`
