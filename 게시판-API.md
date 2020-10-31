## 글 쓰기
### Request

* url

  `/v1/board/post`

* method

  `POST`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|		

* request body
  ```
  {
      "title": {{String}},
      "content": {{String}},
      "category": {{Long}},
      "city": {{Long}},
      "userTag": {{Long}},
      "recruitNumber": {{Integer}},
      "date": {{String}},
      "place": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |title|String|글 제목||O|
  |content|String|글 내용||O|
  |category|String|모집 운동 타입||O|
  |city|String|모임 위치||O|
  |userTag|String|유저 특징||O|
  |recruitNumber|String|모집 인원 수||O|
  |date|String|마감 시간||O|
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
      |message|String|회원가입 성공 메세지||O|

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


## 글 목록 불러오기
* url

  `/v1/board`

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
          "message": "글 조회 성공"
          "data": [
              {
                  "boardId": {{Integer}},
                  "hostId": {{Integer}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{Integer}},
                  "exercise": {{String}},
                  "city": {{String}},
                  "recruitNumber": {{Integer}}
              },
              {
                  "boardId": {{Integer}},
                  "hostId": {{Integer}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{Integer}},
                  "exercise": {{String}},
                  "city": {{String}},
                  "recruitNumber": {{Integer}}
              },
              ...
          ]
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|회원가입 성공 메세지||O|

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




## 글 내용 읽기

## 글 삭제

## 글 수정
