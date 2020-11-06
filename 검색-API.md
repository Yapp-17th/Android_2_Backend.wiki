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
          "message": "글이 정상적으로 업로드 되었습니다."
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|글 쓰기 성공 메세지||O|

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
