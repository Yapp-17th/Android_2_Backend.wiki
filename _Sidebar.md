.  * 이미 회원 가입 되어있는 경우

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