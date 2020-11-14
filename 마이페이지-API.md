- [View My-Profile](#view-my-profile)
  * [Request](#request)
  * [Response](#response)
- [Edit My Profile](#edit-my-profile)
  * [Request](#request-1)
  * [Response](#response-1)
- [View History](#view-history)
  * [Request](#request-2)
  * [Response](#response-2)
- [View My History](#view-my-history)
  * [Request](#request-3)
  * [Response](#response-3)
- [View Others History](#view-others-history)
  * [Request](#request-4)
  * [Response](#response-4)
- [View My BookMarks](#view-my-bookmarks)
  * [Request](#request-5)
  * [Response](#response-5)
- [View Apply List](#view-apply-list)
  * [Request](#request-6)
  * [Response](#response-6)
- [View Evaluate List](#view-evaluate-list)
  * [Request](#request-7)
  * [Response](#response-7)
- [Evaluate Like/DisLike](#evaluate-like-dislike)
  * [Request](#request-8)
  * [Response](#response-8)
- [Evaluate Report](#evaluate-report)
  * [Request](#request-9)
  * [Response](#response-9)

## Base URL
`54.152.162.26:8080`

## 테스트용 토큰
|userId|token|
|------|-----|
|1|eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE2MDU0MjQ4MDUsImlhdCI6MTYwNTMzODQwNSwianRpIjoiOWZlNzk2ZTktY2NiOS00MWI0LTk5NDQtMGZlMzZkM2Q3ZjA0IiwidXNlcklkIjoiMSJ9.gGNrfa_ZmeWggdD9nsmcYeqzr3Zfg57_Ix5xd4MarwzeNLv9J9UdvNJiRwVnSbBgmwRejR9pM3Dg0VtuqmdwmQ|
|2|eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE2MDU0MjQ5MTIsImlhdCI6MTYwNTMzODUxMiwianRpIjoiZjFmMmM5YjAtNTQxMC00NzkwLTgwYTYtMDQxMDFlMmY5ZTdhIiwidXNlcklkIjoiMiJ9.Wa61TFQD2n8wZ8l2RcW2Yl-2ItrsWTKzlASPaYwirbgm-ypmwwuuR-LBN7byuBKc54AW7cOLJMo5c5aBsXoYQQ|

## View My-Profile
바텀 네비게이션으로 마이페이지 들어올 때

### Request

* url

  `/v1/user/my-profile`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|		

### Response

* success response

    ```
    {
      "status": 200,
      "success": true,
      "message": "회원 프로필 조회 완료",
      "data": {
          "isMine": true,
          "userName": "짹짹",
          "like": 53,
          "dislike": 3,
          "info": "안녕하세요! 독서와 운동을 좋아하는 짹짹입니다.같이 모여서 운동하면서 건강과 재미 둘 다 잡아봐요!",
          "category": ["달리기", "축구", "배드민턴"],
          "city": "노원구"
      }
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |status|integer|HTTP STATUS CODE|200|O|
    |success|boolean|성공 여부|true|O|
    |data||회원 프로필 데이터||O|
    |data.isMine|Boolean|내 프로필인지 여부|true|O|
    |data.userName|String|회원 닉네임|"짹짹"|O|
    |data.like|Long|회원 좋아요 수|53|O|
    |data.dislike|Long|회원 싫어요 수|3|O|
    |data.info|String|회원 소개||O|
    |data.category|String List|회원 관심 운동 종목|["달리기", "축구", "배드민턴"]|O|
    |data.city|String|회원 주소|노원구|O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## Edit My Profile

### Request

* url

  `/v1/user/my-profile`

* method

  `PUT`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Content-Type|application/json|||	

* request body
  ```
  {
      "userName": {{String}},
      "email": {{String}},
      "nickName": {{String}},
      "address": {{Long}},
      "category": [],
      "intro": {{Long}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |userName|String|카카오톡에서 받아오는 유저 이름||O|
  |email|String|카카오톡에서 받아오는 유저 이메일||O|
  |nickName|String|유저 닉네임(중복X)||O|
  |address|Long|위치||O|
  |category|List<Long>|관심 종목||O|
  |intro|String|자기소개||O|

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "회원 정보 수정이 완료되었습니다!"
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|회원가입 성공 메세지||O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## View History
채팅이나 게시글을 통해 마이페이지 조회할 경우

### Request

* url

  `/v1/user/{userId}/profile`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |userId|Long|히스토리 조회 유저 아이디|O|	

### Response

* success response

    ```
    {
      "status": 200,
      "success": true,
      "message": "회원 프로필 조회 완료",
      "data": {
          "isMine": true,
          "userName": "짹짹",
          "like": 53,
          "dislike": 3,
          "info": "안녕하세요! 독서와 운동을 좋아하는 짹짹입니다.같이 모여서 운동하면서 건강과 재미 둘 다 잡아봐요!",
          "category": ["달리기", "축구", "배드민턴"],
          "city": "노원구"
      }
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |status|integer|HTTP STATUS CODE|200|O|
    |success|boolean|성공 여부|true|O|
    |data||회원 프로필 데이터||O|
    |data.isMine|Boolean|내 프로필인지 여부|true, false|O|
    |data.userName|String|회원 닉네임|"짹짹"|O|
    |data.like|Long|회원 좋아요 수|53|O|
    |data.dislike|Long|회원 싫어요 수|3|O|
    |data.info|String|회원 소개||O|
    |data.category|String List|회원 관심 운동 종목|["달리기", "축구", "배드민턴"]|O|
    |data.city|String|회원 주소|노원구|O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## View My History
내 프로필에서 히스토리 누를 경우

![image](https://user-images.githubusercontent.com/46469385/98494621-c5863f80-2280-11eb-83e8-778b87b615ef.png)

### Request

* url

  `/v1/user/my-profile/history?type=continue`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* query params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |type|String|히스토리 타입(default: "continue"), 종류: "continue", "complete"||		

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "히스토리 조회 성공",
          "type": "continue",
          "data": [
              {
                  "isHost": true,
                  "userName": "짹짹",
                  "isContinue": true,
                  "leftTime": "D-Day",
                  "boardInfo": {
                      "boardId": 1,
                      "title": "급구!! 농구 반코 용병 1명 구합니다",
                      "groupStatus": "진행중",
                      "exercise": "농구",
                      "city": "은평구",
                      "recruitNumber": 3,
                      "recruitedNumber": 2
                  }
              },
              {
                  "isHost": false,
                  "userName": "짹짹",
                  "isContinue": true,
                  "leftTime": "D-2",
                  "boardInfo": {
                      "boardId": 1,
                      "title": "같이 공원 한 바퀴 뛰어요!",
                      "groupStatus": "참여중",
                      "exercise": "러닝",
                      "city": "마포구",
                      "recruitNumber": 15,
                      "recruitedNumber": 12
                  }
              },
              ...
          ]
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|게시판 조회 성공 메세지||O|
      |type|String|히스토리 타입|"continue", "complete"|O|
      |data|List|히스토리 정보 리스트||O|
      |data.isHost|Boolean|호스트 여부|true|O|
      |data.userName|String|내 닉네임|"짹짹"|O|
      |data.isContinue|Boolean|진행중 여부|true|O|
      |data.time|String|날짜/남은 시간, 진행중 여부가 true일 경우는 남은 시간, false일 경우는 모임이 진행된 날짜 표시|"D-Day"|O|
      |data.boardInfo||히스토리 게시판 정보||O|
      |data.boardInfo.boardId|Long|히스토리 게시판 번호|1|O|
      |data.boardInfo.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.boardInfo.groupStatus|String|게시판 state|"참여중"|O|
      |data.boardInfo.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.boardInfo.city|String|모집 위치|"강남구"|O|
      |data.boardInfo.recruitNumber|Integer|모집 총 인원|5|O|
      |data.boardInfo.recruitedNumber|Integer|승인 인원|3|O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## View Others History

### Request

* url

  `/v1/user/{userId}/profile/history`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |userId|Long|히스토리 조회 유저 아이디|O|		


### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "히스토리 조회 성공",
          "type": "complete",
          "data": [
              {
                  "isHost": true,
                  "userName": "짹짹",
                  "isContinue": false,
                  "time": "10/6",
                  "boardInfo": {
                      "boardId": 1,
                      "title": "급구!! 농구 반코 용병 1명 구합니다",
                      "groupStatus": "활동종료",
                      "exercise": "농구",
                      "city": "은평구",
                      "recruitNumber": 3,
                      "recruitedNumber": 2
                  }
              },
              {
                  "isHost": false,
                  "userName": "짹짹",
                  "isContinue": false,
                  "leftTime": "11/12",
                  "boardInfo": {
                      "boardId": 1,
                      "title": "같이 공원 한 바퀴 뛰어요!",
                      "groupStatus": "활동종료",
                      "exercise": "러닝",
                      "city": "마포구",
                      "recruitNumber": 15,
                      "recruitedNumber": 12
                  }
              },
              ...
          ]
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|게시판 조회 성공 메세지||O|
      |type|String|히스토리 타입|항상 "complete"|O|
      |data|List|히스토리 정보 리스트||O|
      |data.isHost|Boolean|호스트 여부|true|O|
      |data.userName|String|상대방 닉네임|"짹짹"|O|
      |data.isContinue|Boolean|진행중 여부|항상 false|O|
      |data.leftTime|String|모임 진행 날짜|"10/11"||
      |data.boardInfo||히스토리 게시판 정보||O|
      |data.boardInfo.boardId|Long|히스토리 게시판 번호|1|O|
      |data.boardInfo.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.boardInfo.groupStatus|String|게시판 state|항상 "참여 완료"|O|
      |data.boardInfo.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.boardInfo.city|String|모집 위치|"강남구"|O|
      |data.boardInfo.recruitNumber|Integer|모집 총 인원|5|O|
      |data.boardInfo.recruitedNumber|Integer|승인 인원|3|O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## View My BookMarks

### Request

* url

  `/v1/user/my-profile/bookmark`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|


### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "북마크 조회 성공"
          "data": [
              {
                  "boardId": 1,
                  "hostId": 3,
                  "hostName": "짹짹",
                  "title": "급하게 농구 용병 3명 구합니다!",
                  "groupStatus": {
                      "code": 0,
                      "name": "모집 중"
                  },
                  "exercise": "농구",
                  "city": "은평구",
                  "isBookMark": true,
                  "recruitNumber": 2,
                  "recruitedNumber": 2,
                  "time": "D-Day",
              },
              {
                  "boardId": 2,
                  "hostId": 5,
                  "hostName": "퐁퐁달퐁",
                  "title": "같이 공원 산책하실분 구해요!",
                  "groupStatus": {
                      "code": 0,
                      "name": "모집 중"
                  },
                  "exercise": "러닝",
                  "city": "강남구",
                  "isBookMark": true,
                  "recruitNumber": 15,
                  "recruitedNumber": 12,
                  "time": "9/30"
              },
              ...
          ]
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|게시판 조회 성공 메세지||O|
      |data|List|북마크 정보 리스트||O|
      |data.boardId|Long|게시판 번호|1|O|
      |data.hostId|Long|호스트 번호|1|O|
      |data.hostName|String|호스트 닉네임|"짹짹"|O|
      |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.groupStatus|String|게시판 state|"모집중"|O|
      |data.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.city|String|모집 위치|"강남구"|O|
      |data.isBookMark|Boolean|북마크 여부|true|O|
      |data.recruitNumber|Integer|총 모집 인원 수|3|O|
      |data.recruitedNumber|Integer|참여 인원 수|3|O|
      |data.time|String|시간|"10/11"|O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## View Apply List
my-history의 진행중 탭에서 본인이 host일 경우 더보기 탭 

### Request

* url

  `/v1/user/my-profile/history/{boardId}/applied`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |boardId|Long|글 번호|O|		

### Response

* success response

    ```
    {
        "status": 200,
        "success": true,
        "message": "신청자 리스트 조회 성공"
        "data": [
            {
                "userId": 1,
                "userName": "짹짹",
                "isHost": false,
                "status": {
                    code: 0,
                    name: "신청중"
                }
            },
            {
                "userId": 2,
                "userName": "퐁퐁달퐁",
                "isHost": false,
                "status": {
                    code: 0,
                    name: "신청중"
                }
              },
              ...
          ]
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |status|integer|HTTP STATUS CODE|200|O|
    |success|boolean|성공 여부|true|O|
    |message|String|게시판 조회 성공 메세지||O|
    |data|List|유저 신청 리스트||O|
    |data.userId|Long|유저 번호|1|O|
    |data.userName|String|유저 닉네임|"짹짹"|O|
    |data.isHost|Boolean|호스트 여부|항상 false|O|
    |data.status||유저 신청 상황||O|
    |data.status.code|Integer||0, 1, 2|O|
    |data.status.code|Integer||"pending", "참여대기중", "참여"|O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## View Evaluate List

my-history의 활동 완료 탭에서 평가하기 탭

### Request

* url

  `/v1/user/my-profile/history/{boardId}/evaluate`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |boardId|Long|글 번호|O|		

### Response

* success response

    ```
    {
        "status": 200,
        "success": true,
        "message": "평가 리스트 조회 성공"
        "data": [
            {
                "userId": 1,
                "userName": "짹짹",
                "isHost": true,
                "isLike": false,
                "isDisLike": false
            },
            {
                "userId": 2,
                "userName": "퐁퐁달퐁",
                "isHost": false,
                "isLike": false,
                "isDisLike": false
              }
          ]
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |status|integer|HTTP STATUS CODE|200|O|
    |success|boolean|성공 여부|true|O|
    |message|String|게시판 조회 성공 메세지||O|
    |data|List|유저 신청 리스트||O|
    |data.userId|Long|유저 번호|1|O|
    |data.userName|String|유저 닉네임|"짹짹"|O|
    |data.isHost|Boolean|호스트 여부|항상 false|O|
    |data.isLike|Boolean|좋아요 여부||O|
    |data.isDisLike|Boolean|싫어요 여부||O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## Evaluate Like/DisLike

### Request

* url

  `/v1/user/my-profile/history/{boardId}/evaluate/{userId}?isLike=true`

* method

  `PUT`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|	

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |boardId|Long|평가할 게시판 번호|O|	
  |userId|Long|평가할 유저 번호|O|	

* query params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |isLike|Boolean|좋아요 여부(default:true), 종류: true, false||

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "평가가 정상적으로 저장 되었습니다."
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|평가 저장 성공 메세지||O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|

## Evaluate Report

### Request

* url

  `/v1/user/my-profile/history/evaluate/report`

* method

  `POST`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* request body
  ```
  {
      "userId": 1,
      "reportType": 7,
      "content": "그냥"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |userId|Long|신고된 유저 번호||O|
  |reportType|Long|신고 타입(기타일 경우 content 필수)||O|
  |content|String|신고 내용|||

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "신고가 정상적으로 접수 되었습니다."
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|평가 저장 성공 메세지||O|

* fail response

  ```
  {
      "status":{{Integer}},
      "success": {{Boolean}},
      "responseType": {{String}},
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |responseType|String|오류 실패 메세지|"USER_NOT_FOUND"|O|
  |message|String|오류 실패 메세지|"사용자를 찾을 수 없습니다"|O|

  |status|success|responseType|message|상황|
  |------|-------|------------|-------|---|
  |401|false|"INACTIVE_USER_FAIL"|"회원 가입이 필요합니다."|탈퇴한 사용자가 게시판 작성을 시도했을 경우|
  |403|false|"SUSPENDED_USER_FAIL"|"신고로 정지된 사용자입니다."|정지된 사용자가 게시판 작성을 시도했을 경우|
  |400|false|"USER_NOT_FOUND"|"사용자를 찾을 수 없습니다"|게시판 작성을 시도하는 사용자가 데이터베이스에 없을 경우|
  |400|false|"CATEGORY_NOT_FOUND"|"카테고리를 찾을 수 없습니다"|운동 카테고리 선택이 올바르지 않은 경우|
  |400|false|"TAG_NOT_FOUND"|"사용자 유형을 찾을 수 없습니다"|사용자 유형 카테고리 선택이 올바르지 않은 경우|
  |400|false|"ADDRESS_NOT_FOUND"|"주소를 찾을 수 없습니다"|주소 카테고리 선택이 올바르지 않은 경우|
  |400|false|"BOARD_TIME_INVALID"|"모임 시간이 올바르지 않습니다."|선택한 모임 시간이 현재를 기준으로 과거인 경우|
  |400|false|"INVALID_METHOD"|"메소드 유형이 잘못 되었습니다."|POST가 아닌 다른 메소드로 요청한 경우|
  |500|false|"INTERNAL_SERVER_ERROR"|"서버 내부 오류"|서버 내부 오류|
