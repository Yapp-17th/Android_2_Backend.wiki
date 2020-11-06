## Base URL
`http://35.173.244.190:8080`

## 테스트용 토큰
|userId|token|
|------|-----|
|1|eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE2MDQ3NTQ2MjAsImlhdCI6MTYwNDY2ODIyMCwianRpIjoiNjAxZjhlZjUtMDlkZC00M2E4LWIxNDEtMmVkYzIzMzhmOWFiIiwidXNlcklkIjoiMSJ9.iGcz5rOzHLIOKaRFwic5gPSQkVGo894UE1cqJDOfd1KFs0h30Om7osRQ94wJaqIK0KZ8bP8zsTK2dE4QGcoHWw|
|2|eyJhbGciOiJIUzUxMiJ9.eyJleHAiOjE2MDQ3NTU2NjUsImlhdCI6MTYwNDY2OTI2NSwianRpIjoiNDE2YTQ3N2MtMjY2Yy00ZWFlLTk1YTMtMmRmNTlmYmE0ZDRjIiwidXNlcklkIjoiMiJ9.A8KwnAajQmujhHvuQNyaEVuLOKvwfskZiL87qm2cH1rjewFitaOXvonlINZSOlhVJksDYj0tCTYwA4HuWA5rbA|


## Post Board
게시판 글 작성

### Request

* url

  `/v1/board/search`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|Bearer {token}|Bearer type access token|O|		

* request param
 
  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |title|String|글 제목||O|
  |content|String|글 내용||O|
  |category|Long|모집 운동 타입||O|
  |city|Long|모임 위치||O|
  |userTag|Long|유저 특징||O|
  |recruitNumber|String|모집 인원 수||O|
  |date|LocalDateTime|마감 시간||O|
  |place|String|모임 상세 장소||O|

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "글 목록 조회 성공"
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
                  "isBookMark": true
              },
              {
                  "boardId": 2,
                  "hostId": 5,
                  "hostName": "퐁퐁달퐁",
                  "title": "같이 중랑천 달리실 분!",
                  "groupStatus": {
                      "code": 0,
                      "name": "모집 중"
                  },
                  "exercise": "달리기",
                  "city": "중랑구",
                  "isBookMark": false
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
      |data.hostName|String|호스트 닉네임|"짹짹sut|O|
      |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.groupStatus||게시판 state|0: 모집중, 1: 모집 완료, 2: 활동완료, 3: 모임취소|O|
      |data.code|Integer|state code|0|O|
      |data.name|String|state name|"모집중"|O|
      |data.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.city|String|모집 위치|"강남구"|O|
      |data.isBookMark|Boolean|북마크 활성화 여부|true/false|O|

* fail response

  * request body 값이 비어있는 경우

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

