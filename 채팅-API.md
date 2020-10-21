## Run Docker Containers

**Chatting API Server**

```
docker run -d --name chatting-api -p 8080:8080 dnjscksdn98/yapp-17-chatting-api:1.0.0-beta
```

**Chatting Consumer Server**

```
docker run -d --name chatting-consumer -p 8081:8081 dnjscksdn98/yapp-17-chatting-consumer:1.0.0-beta
```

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

### WebSocket Connection

```
ws://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8081/ws/chat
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
```
[
  {
    "id": 1,
    "status": "ACTIVE",
    "host": {
      ...
    },
    "guest": {
      ...
    }
    "board": {
      ...
    },
    "messages": {
      ...
    }
  }
]
```

### Receiving every message from chat room
- HTTP Method: ```GET```
- Path

```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room/message/{chatRoomId}
```

- Response Body

```
[
  {
    "id": 1,
    "content": "test message",
    "type": "TALK",
    "is_read": false,
    "sender": {
      ...
    }
    "chat_room": {
      ...
    },
    {
      ...
    }
]
```