## Run Docker Containers

**ZooKeeper**

```
docker run -d --name zookeeper -p 2181:2181 wurstmeister/zookeeper
```

**Kafka Broker**

```
docker run -d \
  --name kafka \
  -p 9092:9092 \
  -e KAFKA_ADVERTISED_HOST_NAME={your-ip-address} \
  -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  wurstmeister/kafka
```

**MySQL**

```
docker run -d \
-e MYSQL_ROOT_PASSWORD=password \
-e MYSQL_DATABASE=explanet_dev \
-e MYSQL_USER=tester \
-e MYSQL_PASSWORD=password \
--name mysql \
mysql:5.7
```

**Chatting API Server**

```
docker run -d --name chatting-api -p 8080:8080 dnjscksdn98/yapp-17-chatting-api:1.0.0-beta
```

### WebSocket Connection

```
ws://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/ws/chat
```

### Subscribe Topic Path

- Path 
```
/sub/chat/room/{chatRoomId}
```

### Sending Messages - WebSocket

- Path
```
/pub/v1/chat/message
```

- Request Body

```
{
  "content": "bla bla",
  "type": "TALK",
  "senderId": 1,
  "chatRoomId": 1,
}
```

- Response Body

```
{
  "id": 1,
  "content": "bla bla",
  "type": "TALK",
  "read": false,
  "senderId" 1,
  "senderNickname": "tester",
  "createdAt": "2020-10-22T15:14:34.302583"
}
```

### Sending Messages - HTTP

- HTTP Method: ```POST```
- Path
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/message
```

### Creating new chat room

- HTTP Method: ```POST```
- Path
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room
```
- Request Body
```
{
  "hostId": 1,
  "guestId": 2,
  "boardId": 1
}
```

### Receiving every chat rooms
- HTTP Method: ```GET```
- Path
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room
```
- Response Body

**Chat room without any messages**
```
{
    "transactionTime": "2020-10-24T06:33:44.760194",
    "data": [
        {
            "id": 1,
            "hostId": 1,
            "guestId": 2,
            "boardId": 1,
            "status": "ACTIVE",
            "createdAt": "2020-10-24T06:31:50",
            "lastMessage": null
        }
    ]
}
```

**Chat room with messages**
```
{
    "transactionTime": "2020-10-24T06:35:07.828776",
    "data": [
        {
            "id": 1,
            "hostId": 1,
            "guestId": 2,
            "boardId": 1,
            "status": "ACTIVE",
            "createdAt": "2020-10-24T06:31:50",
            "lastMessage": {
                "id": 1,
                "content": "hello",
                "type": "TALK",
                "senderId": 2,
                "senderNickname": "tester-2",
                "createdAt": "2020-10-24T06:34:56",
                "read": false
            }
        }
    ]
}
```

### Receiving every message from chat room
- HTTP Method: ```GET```
- Path

```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room/message/{chatRoomId}
```

- Response Body

**No messages existing**
```
{
    "transactionTime": "2020-10-24T06:32:16.959663",
    "firstUnreadMessageId": -1,
    "data": []
}
```

**Messages existing**
```
{
    "transactionTime": "2020-10-24T06:35:44.859027",
    "firstUnreadMessageId": 1,
    "data": [
        {
            "id": 1,
            "content": "hello",
            "type": "TALK",
            "senderId": 2,
            "senderNickname": "tester-2",
            "createdAt": "2020-10-24T06:34:56",
            "read": true
        }
    ]
}
```