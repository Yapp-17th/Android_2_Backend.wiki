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

## 테스트용 JWT

```
id: 1 사용자 jwt
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0ZXIxIiwiaWF0IjoxNjA0NjY3MzA5LCJleHAiOjE2MzYyMDMzMTEsImF1ZCI6IiIsInN1YiI6InRlc3RlcjFAZ21haWwuY29tIiwidXNlcklkIjoiMSJ9.Bmbhc-I1r-L-dW5vUzvB9jRsPPKtcqYXutAyWKqkPrc

id: 2 사용자 jwt
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0ZXIyIiwiaWF0IjoxNjA0NjY3MzA5LCJleHAiOjE2MzYyMDMzMTEsImF1ZCI6IiIsInN1YiI6InRlc3RlcjJAZ21haWwuY29tIiwidXNlcklkIjoiMiJ9.iMoSPe9k5Uj6w8qa4eaOIQqjIzI5Scuts3tBbQ4p79g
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
  "isHostRead": false,
  "isGuestRead": false,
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
  |isHostRead|boolean|채팅방 호스트의 채팅 읽음 유무|true/false|
  |isGuestRead|boolean|채팅방 게스트의 채팅 읽음 유무|true/false|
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

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200 / 201|
  |responseType|String|응답 타입|"SUCCESS"|
  |data.id|Long|채팅방 ID|1|
  |data.hostId|Long|호스트 ID|1|
  |data.guestId|Long|게스트 ID|1|
  |data.boardId|Long|게시글 ID|1|
  |data.status|String|채팅방 상태|"ACTIVE"|
  |data.createdAt|Date|채팅방 개설 시간|"2020-10-24T06:35:07.828776"|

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

```
{
    "transactionTime": "2020-11-06T14:10:40.482581",
    "status": 200,
    "responseType": "SUCCESS",
    "data": [
        {
            "id": 1,
            "hostId": 1,
            "guestId": 2,
            "boardId": 1,
            "opponentNickname": "tester",
            "status": "ACTIVE",
            "createdAt": "2020-11-06T14:07:55",
            "lastMessage": {
                "id": 1,
                "content": "운동과 함께 건강한 삶을 시작하는 운동플래닛 이용규칙! 알고 계신가요?\n\n운동플래닛은!\n\n1. 매너로 시작해, 매너로 끝납니다.\n\n욕설, 비방 등 상대방을 상처 주는 말을 하면 신고를 받을 수 있어요! 신고 횟수가 누적되면 해당글 삭제 및 계정정지를 당할 수 있습니다.\n\n\n2. 데이팅 앱이 아닙니다.\n\n온라인 채팅, 오프라인 운동에서 전화번호 , 이름, 메신저 ID 등 개인정보를 묻지 말아 주세요!\n\n3. 운동 후 평가로 더 안전해져요.\n\n운동 후 ‘좋아요’, ‘싫어요’, ‘신고하기’ 리뷰를 통해 호스트와 게스트에 대해 알려주세요! 여러분의 소중한 리뷰가 더욱 안전하고 ‘좋아요’ 가득한 운동플래닛을 만듭니다!,",
                "type": "BOT_MESSAGE",
                "isHostRead": false,
                "isGuestRead": false,
                "senderId": -1,
                "senderNickname": "explanet-bot",
                "createdAt": "2020-11-06T14:07:56"
            },
            "unreadMessages": 1
        }
    ]
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |data|List|채팅방 목록|[{...}]|
  |data.id|Long|채팅방 ID|1|
  |data.hostId|Long|호스트 ID|1|
  |data.guestId|Long|게스트 ID|1|
  |data.boardId|Long|게시글 ID|1|
  |data.opponentNickname|String|상대방 닉네임|"tester"|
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
  |data.lastMessage.isHostRead|boolean|채팅방의 마지막 메시지의 호스트 읽음 유무|false/true|
  |data.lastMessage.isGuestRead|boolean|채팅방의 마지막 메시지의 게스트 읽음 유무|false/true|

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

```
{
    "transactionTime": "2020-11-07T17:15:09.337779",
    "status": 200,
    "responseType": "SUCCESS",
    "firstUnreadMessageId": 4,
    "boardTitle": "yapp-17th",
    "appliedStatus": "APPROVED",
    "data": [
        {
            "id": 1,
            "content": "운동과 함께 건강한 삶을 시작하는 운동플래닛 이용규칙! 알고 계신가요?\n\n운동플래닛은!\n\n1. 매너로 시작해, 매너로 끝납니다.\n\n욕설, 비방 등 상대방을 상처 주는 말을 하면 신고를 받을 수 있어요! 신고 횟수가 누적되면 해당글 삭제 및 계정정지를 당할 수 있습니다.\n\n\n2. 데이팅 앱이 아닙니다.\n\n온라인 채팅, 오프라인 운동에서 전화번호 , 이름, 메신저 ID 등 개인정보를 묻지 말아 주세요!\n\n3. 운동 후 평가로 더 안전해져요.\n\n운동 후 ‘좋아요’, ‘싫어요’, ‘신고하기’ 리뷰를 통해 호스트와 게스트에 대해 알려주세요! 여러분의 소중한 리뷰가 더욱 안전하고 ‘좋아요’ 가득한 운동플래닛을 만듭니다!,",
            "type": "BOT_MESSAGE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": -1,
            "senderNickname": "explanet-bot",
            "createdAt": "2020-11-07T17:14:35"
        },
        {
            "id": 2,
            "content": "'tester2'님이 활동을 신청하셨습니다.,",
            "type": "BOT_MESSAGE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": -1,
            "senderNickname": "explanet-bot",
            "createdAt": "2020-11-07T17:14:43"
        },
        {
            "id": 3,
            "content": "tester2 \n\n👍🏻 0\t👎🏻 0\n\n기본소개\n\nHi my name is tester 2",
            "type": "PROFILE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": 2,
            "senderNickname": "tester2",
            "createdAt": "2020-11-07T17:14:43"
        },
        {
            "id": 4,
            "content": "'tester1'님이 신청을 승인하셨습니다. 운동플래닛에서 건강하고 안전한 운동을 즐기세요!,",
            "type": "BOT_MESSAGE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": -1,
            "senderNickname": "explanet-bot",
            "createdAt": "2020-11-07T17:15:04"
        }
    ]
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |firstUnreadMessageId|Long|안읽은 첫 메시지의 ID|1|
  |boardTitle|String|게시글 제목|"yapp-17th"|
  |appliedStatus|String|게스트 승인 상태|PENDING, APPLIED, APPROVED|
  |data|List|채팅방 메시지 리스트|[{...}]|
  |data.id|Long|메시지 ID|1|
  |data.content|String|메시지 내용|"hello"|
  |data.type|String|메시지 타입|"TALK", "BOT_MESSAGE", "PROFILE"|
  |data.senderId|Long|메시지 전송자 ID|1|
  |data.senderNickname|String|메시지 전송자 닉네임|"tester"|
  |data.createdAt|Date|메시지 전송 시간|"2020-10-24T06:35:07.828776"|
  |data.isHostRead|boolean|메시지의 호스트 읽음 유무|false/true|
  |data.isGuestRead|boolean|메시지의 게스트 읽음 유무|false/true|

## 게시글 신청하기

**HTTP Method**
- ```POST```

**Path**
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/board/{boardId}/apply
```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**
```
{
    "chatRoomId": 1
}
```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|-----|
  |chatRoomId|Long|채팅방 ID|1|O|

**ResponseBody**
```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

**실시간 버튼 업데이트용 웹소켓 메시지**

```
{
  "realTimeUpdateType": APPLIED
}
```

## 신청한 사용자 승인하기

**HTTP Method**
- ```POST```

**Path**
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/board/{boardId}/approve
```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**
```
{
    "chatRoomId": 1,
    "guestId": 2
}
```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|-----|
  |chatRoomId|Long|채팅방 ID|1|O|
  |guestId|Long|게스트 ID|1|O|

**ResponseBody**
```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

**실시간 버튼 업데이트용 웹소켓 메시지**

```
{
  "realTimeUpdateType": APPROVED
}
```

## 승인된 신청자 취소

**HTTP Method**
- ```DELETE```

**Path**
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/board/{boardId}/approve
```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**
```
{
    "chatRoomId": 1,
    "guestId": 2
}
```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|-----|
  |chatRoomId|Long|채팅방 ID|1|O|
  |guestId|Long|게스트 ID|1|O|

**ResponseBody**
```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

**실시간 버튼 업데이트용 웹소켓 메시지**

```
{
  "realTimeUpdateType": DISAPPROVED
}
```

## 채팅 메시지 읽음 처리

**HTTP Method**
- ```PUT```

**Path**
```
http://ec2-54-180-29-231.ap-northeast-2.compute.amazonaws.com:8080/v1/chat/room/{chatRoomId}/message/{messageId}
```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Response Body**

```
{
    "transactionTime": "2020-11-07T16:10:57.010781",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다",
    "data": {
        "id": 5,
        "content": "hello",
        "type": "TALK",
        "isHostRead": true,
        "isGuestRead": false,
        "senderId": 2,
        "senderNickname": "tester2",
        "createdAt": "2020-11-07T16:09:34"
    }
}
```