- [Edit Profile](#edit-profile)
  * [Request](#request)
  * [Response](#response)
- [View My History](#view-my-history)
  * [Response](#response-1)
- [View Others History](#view-others-history)
  * [Response](#response-2)
- [View BookMarks](#view-bookmarks)
  * [Response](#response-3)
- [View Evaluate List](#view-evaluate-list)
  * [Response](#response-4)
- [Evaluate Like/DisLike](#evaluate-like-dislike)
  * [Response](#response-5)
- [Evaluate Report](#evaluate-report)
  * [Response](#response-6)

## Edit Profile
### Request

* url

  `/v1/user/profile/{userId}`

* method

  `PUT`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|		

* request body
  ```
  {
      "nickName": {{String}},
      "address": {{Long}},
      "category": [],
      "intro": {{Long}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |nickName|String|유저 닉네임(중복X)|||
  |address|Long|위치|||
  |category|List<Long>|관심 종목|||
  |intro|String|자기소개|||

### Response

* success response

    ```
    {
      "status": 200,
      "success": true,
      "message": "회원 정보 수정 완료"
    }
    ```

    |Field|Type|Description|Example|Required|
    |-----|----|-----------|-------|--------|
    |status|integer|HTTP STATUS CODE|200|O|
    |success|boolean|성공 여부|true|O|
    |message|String|회원 정보 수정 성공 메세지||O|

* fail response

  * request body 값이 모두 비어있는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "필요한 값이 없습니다"
  }
  ```

  * 닉네임 중복일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "중복된 닉네임입니다"
  }
  ```

  * 서버 내부 오류

  ```
  {
      "status": 500,
      "success": false,
      "message": "서버 내부 오류"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |message|String|서버 내부 오류 실패 메세지||O|

## View My History
* url

  `/v1/user/profile/my-history/{userId}?filter="continue"`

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

* query params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |filter|String|히스토리 조회 방법(default:"continue"), 종류: "continue", "complete"||	

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "히스토리 조회 성공"
          "data": [
              {
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}}
              },
              {
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}}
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
      |data|List|게시판 정보 리스트||O|
      |data.boardId|Long|게시판 번호|1|O|
      |data.hostId|Long|호스트 번호|1|O|
      |data.hostName|String|호스트 닉네임|"짹짹"|O|
      |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.groupStatus|String|게시판 state|"모집중"|O|
      |data.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.city|String|모집 위치|"강남구"|O|

* fail response

  * path param이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "유저 아이디가 없습니다."
  }
  ```

  * access token이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "토큰이 없습니다."
  }
  ```

  * access token이 만료 되었을 경우/유효하지 않은 토큰인 경우

  ```
  {
      "status": 401,
      "success": false,
      "message": "access token refresh가 필요합니다."
  }
  ```

  * 서버 내부 오류

  ```
  {
      "status": 500,
      "success": false,
      "message": "서버 내부 오류"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |message|String|서버 내부 오류 실패 메세지||O|

## View Others History
* url

  `/v1/user/profile/others-history/{userId}`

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
          "message": "히스토리 조회 성공"
          "data": [
              {
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}}
              },
              {
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}}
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
      |data|List|게시판 정보 리스트||O|
      |data.boardId|Long|게시판 번호|1|O|
      |data.hostId|Long|호스트 번호|1|O|
      |data.hostName|String|호스트 닉네임|"짹짹"|O|
      |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.groupStatus|String|게시판 state|"모집중"|O|
      |data.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.city|String|모집 위치|"강남구"|O|

* fail response

  * path param이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "유저 아이디가 없습니다."
  }
  ```

  * access token이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "토큰이 없습니다."
  }
  ```

  * access token이 만료 되었을 경우/유효하지 않은 토큰인 경우

  ```
  {
      "status": 401,
      "success": false,
      "message": "access token refresh가 필요합니다."
  }
  ```

  * 서버 내부 오류

  ```
  {
      "status": 500,
      "success": false,
      "message": "서버 내부 오류"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |message|String|서버 내부 오류 실패 메세지||O|

## View BookMarks
* url

  `/v1/user/profile/bookMark/{userId}`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |userId|Long|북마크 조회 유저 아이디|O|		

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
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}}
              },
              {
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}}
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
      |data|List|게시판 정보 리스트||O|
      |data.boardId|Long|게시판 번호|1|O|
      |data.hostId|Long|호스트 번호|1|O|
      |data.hostName|String|호스트 닉네임|"짹짹"|O|
      |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.groupStatus|String|게시판 state|"모집중"|O|
      |data.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.city|String|모집 위치|"강남구"|O|

* fail response

  * path param이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "유저 아이디가 없습니다."
  }
  ```

  * access token이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "토큰이 없습니다."
  }
  ```

  * access token이 만료 되었을 경우/유효하지 않은 토큰인 경우

  ```
  {
      "status": 401,
      "success": false,
      "message": "access token refresh가 필요합니다."
  }
  ```

  * 서버 내부 오류

  ```
  {
      "status": 500,
      "success": false,
      "message": "서버 내부 오류"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |message|String|서버 내부 오류 실패 메세지||O|

## View Evaluate List
* url

  `/v1/user/profile/evaluate/{boardId}`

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

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "평가 리스트 조회 성공"
          "data": [
              {
                  "userId": {{Long}},
                  "userName": {{String}},
                  "isHost": {{Boolean}}
              },
              {
                  "userId": {{Long}},
                  "userName": {{String}},
                  "isHost": {{Boolean}}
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
      |data|List|유저 평가 정보 리스트||O|
      |data.userId|Long|유저 번호|1|O|
      |data.userName|String|유저 닉네임|"짹짹"|O|
      |data.isHost|Boolean|호스트 여부|true|O|

## Evaluate Like/DisLike

* url

  `/v1/user/profile/evaluate/{userId}?isLike=true`

* method

  `PUT`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|	

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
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

  * params 값이 비어있는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "필요한 값이 없습니다"
  }
  ```

  * access token이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "토큰이 없습니다."
  }
  ```

  * access token이 만료 되었을 경우/유효하지 않은 토큰인 경우

  ```
  {
      "status": 401,
      "success": false,
      "message": "access token refresh가 필요합니다."
  }
  ```

  * 서버 내부 오류

  ```
  {
      "status": 500,
      "success": false,
      "message": "서버 내부 오류"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |message|String|서버 내부 오류 실패 메세지||O|


## Evaluate Report

* url

  `/v1/user/profile/report`

* method

  `POST`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* request body
  ```
  {
      "reporterId": {{Long}},
      "reportedId": {{Long}},
      "reportType": {{Integer}},
      "content": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |reporterId|Long|신고자 유저 번호||O|
  |reportedId|Long|신고된 유저 번호||O|
  |reportType|String|신고 타입(기타일 경우 content 필수)||O|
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

  * params 값이 비어있는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "필요한 값이 없습니다"
  }
  ```

  * access token이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "토큰이 없습니다."
  }
  ```

  * access token이 만료 되었을 경우/유효하지 않은 토큰인 경우

  ```
  {
      "status": 401,
      "success": false,
      "message": "access token refresh가 필요합니다."
  }
  ```

  * 서버 내부 오류

  ```
  {
      "status": 500,
      "success": false,
      "message": "서버 내부 오류"
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|500|O|
  |success|boolean|성공 여부|false|O|
  |message|String|서버 내부 오류 실패 메세지||O|