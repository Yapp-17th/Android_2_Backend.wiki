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
  
  * header

      |method|parameter|Description|Required|
      |-----|----------|-----------|--------|
      |Authorization|{{token}}|access token|O|	

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "회원가입을 축하드립니다!\n운동플래닛과 건강한 운동생활을\n시작해보세요!"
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

  * 이미 가입 된 사용자일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "이미 가입한 사용자입니다"
  }
  ```

  * 닉네임 중복일 경우

  ```
  {
      "status": 500,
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


## 글 목록 불러오기

## 글 내용 읽기

## 글 삭제

## 글 수정
