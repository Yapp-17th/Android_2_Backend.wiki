# User Auth
## 회원 가입

### Request

* url

  `/sign`

* method

  `POST`

* request body
  ```
  {
      "userName": {{String}},
      "email": {{String}},
      "accessToken": {{String}},
      "nickName": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |userName|String|카카오톡에서 받아오는 유저 이름||O|
  |email|String|카카오톡에서 받아오는 유저 이메일||O|
  |accessToken|String|로그인 토큰||O|
  |nickName|String|유저 닉네임(중복X)||O|

### Response

* success response

  ```
  {
      "status": 200,
      "success": true,
      "message": {{String}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|200|O|
  |success|boolean|성공 여부|true|O|
  |message|String|로그인 성공 메세지||O|

* fail response
  * 이미 회원 가입 되어있는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "이미 회원가입이 되어있습니다."
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|400|O|
  |success|boolean|성공 여부|false|O|
  |message|String|로그인 실패 메세지||O|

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
  |message|String|로그인 실패 메세지||O|

## 로그인

```
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 로그 아웃

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 회원 탈퇴

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

- - -

# 게시판
* 글 쓰기

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 글 목록 불러오기

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 글 내용 읽기

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 글 삭제

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 글 수정

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|


- - -

# 채팅
* 활동 승인

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

- - -

# 마이페이지
* 프로필 작성

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 프로필 수정

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|

* 좋아요/싫어요/신고

```json
{

}
```

|Field|Type|Description|Example|Required|
|-----|----|-----------|-------|--------|