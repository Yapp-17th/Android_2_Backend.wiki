# 마이페이지 API
## 프로필 수정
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

## 히스토리
진행중, 활동 완료
## 스크랩 조회
## 평가하기 - 조회
## 평가하기 - 좋아요
## 평가하기 - 싫어요
## 평가하기 - 신고
