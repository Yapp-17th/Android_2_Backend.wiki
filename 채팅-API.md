## 테스트용 JWT

```
id: 1 사용자 jwt
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0ZXIxIiwiaWF0IjoxNjA0NjY3MzA5LCJleHAiOjE2MzYyMDMzMTEsImF1ZCI6IiIsInN1YiI6InRlc3RlcjFAZ21haWwuY29tIiwidXNlcklkIjoiMSJ9.Bmbhc-I1r-L-dW5vUzvB9jRsPPKtcqYXutAyWKqkPrc

id: 2 사용자 jwt
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ0ZXN0ZXIyIiwiaWF0IjoxNjA0NjY3MzA5LCJleHAiOjE2MzYyMDMzMTEsImF1ZCI6IiIsInN1YiI6InRlc3RlcjJAZ21haWwuY29tIiwidXNlcklkIjoiMiJ9.iMoSPe9k5Uj6w8qa4eaOIQqjIzI5Scuts3tBbQ4p79g
```

## WebSocket Connection

**Endpoint**

- ```ws://52.78.52.254:8080/ws/chat/websocket```

## Subscribe Topic Endpoint

**채팅방 안 - Endpoint**
- ```/sub/chat/room/{chatRoomId}```

**채팅방 목록 - Endpoint**
- ```/sub/user/{userId}/chat/room```

## 메시지 전송하기

**Endpoint**

- ```/pub/v1/chat/message```

**Request Body**

```
{
  "content": "hello",
  "type": "TALK",
  "senderId": 1,
  "chatRoomId": 1,
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |content|String|Message Content|"hello"|O|
  |type|String|Message Type|TALK|O|
  |senderId|Long|Sender ID|1|O|
  |chatRoomId|Long|Chat Room ID|1|O|

</details>

**Response Body**

✅ success response

```
{
  "id": 1,
  "content": "hello",
  "type": "TALK",
  "isHostRead": false,
  "isGuestRead": false,
  "chatRoomId": 1,
  "senderId" 1,
  "senderNickname": "tester",
  "createdAt": "2020-10-31T23:12:00.041295"
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |id|Long|Message ID|1|
  |content|String|Message Content|"hello"|
  |type|String|Message Type|"TALK"|
  |isHostRead|boolean|채팅방 호스트의 채팅 읽음 유무|true/false|
  |isGuestRead|boolean|채팅방 게스트의 채팅 읽음 유무|true/false|
  |chatRoomId|Long|채팅방 아이디|1|
  |senderId|Long|전송자 아이디|1|
  |senderNickname|String|전송자 닉네임|"tester"|
  |createdAt|Date|메시지가 보내진 시간|"2020-10-31T23:12:00.041295"|

</details>

## 채팅방 생성하기

**HTTP Method**
- ```POST```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/chat/room```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**
```
{
  "hostId": 1,
  "boardId": 1
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |hostId|Long|게시글 호스트의 ID|1|
  |boardId|Long|게시글 ID|1|

</details>

**Response Body**

✅ success response

- 성공적으로 채팅방 생성한 경우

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

- 이미 채팅방이 존재할 경우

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

<details close>
<summary>data description</summary>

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

</details>

🚫 error response

```
{
    "status":{{Integer}},
    "success": {{Boolean}},
    "responseType": {{String}},
    "message": {{String}}
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|채팅방 개설을 시도하는 사용자가 데이터베이스에 없을 경우 / 해당 hostId를 가진 사용자가 없는 경우|
  |400|false|"BOARD_NOT_FOUND"|"게시글을 찾을 수 없습니다"|해당 boardId를 가진 게시글이 없는 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 채팅방 나가기

**HTTP Method**
- ```DELETE```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/chat/room/{chatRoomId}```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**ResponseBody**

✅ success response

```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

</details>

- 실시간 웹소켓 메시지

```
{
  // 나머지 값들은 모두 null
  "realTimeUpdateType": "USER_EXITED"
}
```

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|채팅방 나가기를 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CHATROOM_NOT_FOUND"|"채팅방을 찾을 수 없습니다"|해당 chatRoomId를 가진 채팅방이 없는 경우|
  |400|false|"ALREADY_EXITED"|"이 사용자는 이미 이 채팅방을 나갔습니다"|해당 채팅방을 이미 나간 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 채팅방 목록 가져오기

**HTTP Method**
- ```GET```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/chat/room```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Response Body**

✅ success response

- 채팅방이 없는 경우

```
{
    "transactionTime": "2020-11-22T23:31:45.041932",
    "status": 200,
    "responseType": "SUCCESS",
    "data": []
}
```

- 채팅방이 있는 경우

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

<details close>
<summary>data description</summary>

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

</details>

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|채팅방 목록 조회를 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 채팅방의 모든 메시지 가져오기

**HTTP Method**
- ```GET```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/chat/room/{chatRoomId}/message```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Response Body**

✅ success response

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
            "content": "운동과 함께 건강한 삶을 시작하는 운동플래닛 이용규칙! 알고 계신가요?\n\n운동플래닛은!\n\n1. 매너로 시작해, 매너로 끝납니다.\n\n욕설, 비방 등 상대방을 상처 주는 말을 하면 신고를 받을 수 있어요! 신고 횟수가 누적되면 해당글 삭제 및 계정정지를 당할 수 있습니다.\n\n\n2. 데이팅 앱이 아닙니다.\n\n온라인 채팅, 오프라인 운동에서 전화번호 , 이름, 메신저 ID 등 개인정보를 묻지 말아 주세요!\n\n3. 운동 후 평가로 더 안전해져요.\n\n운동 후 ‘좋아요’, ‘싫어요’, ‘신고하기’ 리뷰를 통해 호스트와 게스트에 대해 알려주세요! 여러분의 소중한 리뷰가 더욱 안전하고 ‘좋아요’ 가득한 운동플래닛을 만듭니다!",
            "type": "BOT_MESSAGE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": -1,
            "senderNickname": "explanet-bot",
            "createdAt": "2020-11-07T17:14:35"
        },
        {
            "id": 2,
            "content": "'tester2'님이 활동을 신청하셨습니다.",
            "type": "BOT_MESSAGE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": -1,
            "senderNickname": "explanet-bot",
            "createdAt": "2020-11-07T17:14:43"
        },
        {
            "id": 3,
            "content": "{"senderNickname": "tester2", "like": 0, "dislike": 0, "intro": "안녕하세요 테스터입니다"}",
            "type": "PROFILE",
            "isHostRead": false,
            "isGuestRead": true,
            "senderId": 2,
            "senderNickname": "tester2",
            "createdAt": "2020-11-07T17:14:43"
        },
        {
            "id": 4,
            "content": "'tester1'님이 신청을 승인하셨습니다. 운동플래닛에서 건강하고 안전한 운동을 즐기세요!",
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

<details close>
<summary>data description</summary>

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

</details>

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|채팅방 메시지 조회를 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CHATROOM_NOT_FOUND"|"채팅방을 찾을 수 없습니다"|해당 chatRoomId를 가진 채팅방이 없는 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 게시글 신청하기

**HTTP Method**
- ```POST```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/board/{boardId}/apply```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**

```
{
    "chatRoomId": 1
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|-----|
  |chatRoomId|Long|채팅방 ID|1|O|

</details>

**ResponseBody**

✅ success response
```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

</details>

- 실시간 버튼 업데이트용 웹소켓 메시지

```
{
  // 나머지 값들은 모두 null
  "realTimeUpdateType": APPLIED
}
```

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시글 신청을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CHATROOM_NOT_FOUND"|"채팅방을 찾을 수 없습니다"|해당 chatRoomId를 가진 채팅방이 없는 경우|
  |400|false|"BOARD_NOT_FOUND"|"게시글을 찾을 수 없습니다"|해당 boardId를 가진 게시글이 없는 경우|
  |400|false|"CANNOT_APPLY"|"신청을 할 수 없는 게시글입니다"|해당 게시글이 완료 혹은 취소가 된 경우 OR 호스트 혹은 게스트가 방을 나간 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 신청한 사용자 승인하기

**HTTP Method**
- ```POST```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/board/{boardId}/approve```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**
```
{
    "chatRoomId": 1,
    "guestId": 2
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|-----|
  |chatRoomId|Long|채팅방 ID|1|O|
  |guestId|Long|게스트 ID|1|O|

</details>

**ResponseBody**

✅ success response
```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

</details>

- 실시간 버튼 업데이트용 웹소켓 메시지

```
{
  // 나머지 값들은 모두 null
  "realTimeUpdateType": APPROVED
}
```

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|호스트가 없는 경우 OR 게스트가 없는 경우|
  |400|false|"CHATROOM_NOT_FOUND"|"채팅방을 찾을 수 없습니다"|해당 chatRoomId를 가진 채팅방이 없는 경우|
  |400|false|"BOARD_NOT_FOUND"|"게시글을 찾을 수 없습니다"|해당 boardId를 가진 게시글이 없는 경우|
  |400|false|"CANNOT_APPROVE"|"승인을 할 수 없는 게시글입니다"|해당 게시글이 완료 혹은 취소가 된 경우 OR 호스트 혹은 게스트가 방을 나간 경우|
  |400|false|"WRONG_CHATROOM_HOST"|"이 사용자는 채팅방의 호스트가 아닙니다"|승인을 요청하는 사용자가 해당 채팅방의 호스트가 아닌 경우|
  |400|false|"WRONG_CHATROOM_GUEST"|"이 사용자는 채팅방의 게스트가 아닙니다"|승인을 받으려는 사용자가 해당 채팅방의 게스트가 아닌 경우|
  |400|false|"GUEST_APPLY_NOT_FOUND"|"게스트가 아직 신청하지 않았습니다"|게스트가 아직 신청을 하지 않은 경우|
  |400|false|"ALREADY_APPROVED"|"이 사용자는 이미 승인받은 상태입니다"|게스트가 이미 승은을 받은 경우|
  |400|false|"NO_SPACE_TO_APPLY"|"더 이상 승인을 해줄 자리가 없습니다"|자리가 꽉 차서 더이상 승인을 해주지 못하는 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 승인된 신청자 취소하기

**HTTP Method**
- ```DELETE```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/board/{boardId}/approve```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Request Body**
```
{
    "chatRoomId": 1,
    "guestId": 2
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|-----|
  |chatRoomId|Long|채팅방 ID|1|O|
  |guestId|Long|게스트 ID|1|O|

</details>

**ResponseBody**

✅ success response
```
{
    "transactionTime": "2020-11-06T10:17:20.692338",
    "status": 200,
    "responseType": "SUCCESS",
    "message": "성공적으로 API를 호출했습니다"
}
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|

</details>

- 실시간 버튼 업데이트용 웹소켓 메시지

```
{
  // 나머지 값들은 모두 null
  "realTimeUpdateType": DISAPPROVED
}
```

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|호스트가 없는 경우 OR 게스트가 없는 경우|
  |400|false|"CHATROOM_NOT_FOUND"|"채팅방을 찾을 수 없습니다"|해당 chatRoomId를 가진 채팅방이 없는 경우|
  |400|false|"BOARD_NOT_FOUND"|"게시글을 찾을 수 없습니다"|해당 boardId를 가진 게시글이 없는 경우|
  |400|false|"CANNOT_DISAPPROVE"|"거절을 할 수 없는 게시글입니다"|해당 게시글이 완료 혹은 취소가 된 경우 OR 호스트 혹은 게스트가 방을 나간 경우|
  |400|false|"WRONG_CHATROOM_HOST"|"이 사용자는 채팅방의 호스트가 아닙니다"|승인을 요청하는 사용자가 해당 채팅방의 호스트가 아닌 경우|
  |400|false|"WRONG_CHATROOM_GUEST"|"이 사용자는 채팅방의 게스트가 아닙니다"|승인을 받으려는 사용자가 해당 채팅방의 게스트가 아닌 경우|
  |400|false|"IS_NOT_APPROVED"|"이 사용자는 승인 상태가 아닙니다"|승인되지 않은 사용자인경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>

## 채팅 메시지 읽음 처리

**HTTP Method**
- ```PUT```

**Endpoint**
- ```http://52.78.52.254/api/chatting-service/v1/chat/room/{chatRoomId}/message/{messageId}```

**Request Header**
- ```Authorization```: ```Bearer {jwt token}```

**Response Body**

✅ success response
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

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example
  |-----|----|-----------|-------|
  |transactionTime|Date|서버 요청 시간|"2020-10-24T06:35:07.828776"|
  |status|Integer|응답 상태코드|200|
  |responseType|String|응답 타입|"SUCCESS"|
  |message|String|응답 메시지|"성공적으로 API를 호출했습니다"|
  |data|Object|업데이트된 메시지 객체||

</details>

🚫 error response

```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
```

<details close>
<summary>data description</summary>

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 타입|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|요청을 보낸 사용자가 없는 경우|
  |400|false|"CHATROOM_NOT_FOUND"|"채팅방을 찾을 수 없습니다"|해당 chatRoomId를 가진 채팅방이 없는 경우|
  |400|false|"MESSAGE_NOT_FOUND"|"메시지를 찾을 수 없습니다"|해당 messageId를 가진 메시지가 없는 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

</details>