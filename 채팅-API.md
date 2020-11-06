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

## WebSocket Connection

**Path**

```
ws://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/ws/chat
```

## Subscribe Topic Path

**Path**

```
/sub/chat/room/{chatRoomId}
```

## 메시지 전송하기 - WebSocket

**Path**

```
/pub/v1/chat/message
```

**Request**

```
{
  "content": "hello",
  "type": "TALK",
  "senderId": 1,
  "chatRoomId": 1,
}
```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |content|String|Message Content|"hello"|O|
  |type|String|Message Type|TALK|O|
  |senderId|Long|Sender ID|1|O|
  |chatRoomId|Long|Chat Room ID|1|O|

**Response**

```
{
  "id": 1,
  "content": "hello",
  "type": "TALK",
  "hostRead": false,
  "guestRead": false,
  "senderId" 1,
  "senderNickname": "tester",
  "createdAt": "2020-10-31T23:12:00.041295"
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |id|Long|Message ID|1|
  |content|String|Message Content|"hello"|
  |type|String|Message Type|"TALK"|
  |hostRead|boolean|채팅방 호스트의 채팅 읽음 유무|true/false|
  |guestRead|boolean|채팅방 게스트의 채팅 읽음 유무|true/false|
  |senderId|Long|Sender ID|1|
  |senderNickname|String|Sender Nickname|"tester"|
  |createdAt|Date|메시지가 보내진 시간|"2020-10-31T23:12:00.041295"|

## 채팅방 생성하기

**HTTP Method**
  - ```POST```

**Path**

```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room
```

**Request Header**

- ```Authorization```: ```Bearer {jwt token}```

**Request Body**

```
{
  "hostId": 1,
  "boardId": 1
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |hostId|Long|게시글 호스트의 ID|1|
  |boardId|Long|게시글 ID|1|

**Response Body**

성공적으로 채팅방 생성한 경우

```
{
    "transactionTime": "2020-11-05T23:32:01.693688",
    "status": 201,
    "responseType": "SUCCESS",
    "data": {
        "id": 1,
        "hostId": 1,
        "guestId": 2,
        "boardId": 1,
        "status": "ACTIVE",
        "createdAt": "2020-11-05T23:32:01.619388",
        "unreadMessages": 0
    }
}
```

이미 채팅방이 존재할 경우

```
{
    "transactionTime": "2020-11-05T23:32:47.338092",
    "status": 200,
    "responseType": "CHATROOM_ALREADY_CREATED",
    "data": {
        "id": 1,
        "hostId": 1,
        "guestId": 2,
        "boardId": 1,
        "status": "ACTIVE",
        "createdAt": "2020-11-05T23:32:02",
        "unreadMessages": 0
    }
}
```

## 채팅방 가져오기

**HTTP Method**
  - ```GET```

**Path**

```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room
```

**Request Header**

  - ```Authorization```: ```Bearer {jwt token}```

**Response Body**

채팅방에 메시지가 존재하지 않을 경우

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
            "lastMessage": null,
            "unreadMessages": 0
        }
    ]
}
```

채팅방에 메시지가 존재할 경우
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
                "hostRead": false,
                "guestRead": false
            },
            "unreadMessages": 1
        }
    ]
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |data.id|Long|채팅방 ID|1|
  |data.hostId|Long|호스트 ID|1|
  |data.guestId|Long|게스트 ID|1|
  |data.boardId|Long|게시글 ID|1|
  |data.status|String|채팅방 상태|"ACTIVE"|
  |data.createdAt|Date|채팅방 개설 시간|"2020-10-24T06:35:07.828776"|
  |data.unreadMessages|Long|안읽은 메시지 개수|1|
  |data.lastMessage|Object|채팅방의 마지막 메시지|null/Object|
  |data.lastMessage.id|Long|채팅방의 마지막 메시지의 ID|1|
  |data.lastMessage.content|String|채팅방의 마지막 메시지 내용|"hello"|
  |data.lastMessage.type|String|채팅방의 마지막 메시지의 타입|"TALK"|
  |data.lastMessage.senderId|Long|채팅방의 마지막 메시지의 전송자 ID|1|
  |data.lastMessage.senderNickname|String|채팅방의 마지막 메시지의 전송자 닉네임|"tester"|
  |data.lastMessage.createdAt|Date|채팅방의 마지막 메시지의 전송 시간|"2020-10-24T06:35:07.828776"|
  |data.lastMessage.hostRead|boolean|채팅방의 마지막 메시지의 호스트 읽음 유무|false/true|
  |data.lastMessage.guestRead|boolean|채팅방의 마지막 메시지의 게스트 읽음 유무|false/true|

## 채팅방의 모든 메시지 가져오기

**HTTP Method**
  - ```GET```

**Path**

```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room/{chatRoomId}/message
```

**Request Header**

  - ```Authorization```: ```Bearer {jwt token}```

**Response Body**

채팅 메시지가 존재하지 않을 경우

```
{
    "transactionTime": "2020-10-24T06:32:16.959663",
    "firstUnreadMessageId": -1,
    "data": []
}
```

채팅 메시지가 존재할 경우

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
            "hostRead": true,
            "guestRead": false
        }
    ]
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |firstUnreadMessageId|Long|안읽은 첫 메시지의 ID|1|
  |data|List|채팅방 메시지 리스트|[{...}]|
  |data.id|Long|메시지 ID|1|
  |data.content|String|메시지 내용|"hello"|
  |data.type|String|메시지 타입|"TALK"|
  |data.senderId|Long|메시지 전송자 ID|1|
  |data.senderNickname|String|메시지 전송자 닉네임|"tester"|
  |data.createdAt|Date|메시지 전송 시간|"2020-10-24T06:35:07.828776"|
  |data.hostRead|boolean|메시지의 호스트 읽음 유무|false/true|
  |data.guestRead|boolean|메시지의 게스트 읽음 유무|false/true|