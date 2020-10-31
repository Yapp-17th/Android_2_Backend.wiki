- [Post Board](#post-board)
  * [Request](#request)
  * [Response](#response)
- [Get Post List](#get-post-list)
  * [Response](#response-1)
- [Get Board Content](#get-board-content)
  * [Response](#response-2)
- [Delete Post](#delete-post)
  * [Response](#response-3)
- [Edit Post](#edit-post)
  * [Response](#response-4)
- [Create BookMark](#create-bookmark)
  * [Request](#request-1)
  * [Response](#response-5)
- [Delete BookMark](#delete-bookmark)
  * [Request](#request-2)
  * [Response](#response-6)

## Post Board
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


## Get Post List
* url

  `/v1/board/retrieve`

* method

  `POST`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* request body

  ```
  {
      "limit": {{Integer}},
      "offset": {{Integer}},
      "sorting": {{String}},
      "category": [ ],
      "city": [ ]
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |limit|Integer|조회할 글 수(default:전체 조회)|20||
  |offset|Integer|조회할 글 시작 번호(default:0)|20||
  |sorting|String|조회할 글 정렬 방법(default:"latest")|"latest", "remain", "deadline"||
  |category|List<Long>|운동 종목 필터링(default:전체 조회|[1, 2, 3]||
  |city|List<Long>|모임 지역 조회(default:전체 조회)|[1, 2, 3]||

		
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
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}},
                  "isBookMark": {{Boolean}}
              },
              {
                  "boardId": {{Long}},
                  "hostId": {{Long}},
                  "hostName": {{String}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}},
                  "isBookMark": {{Boolean}}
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


## Get Board Content
* url

  `/v1/board/{boardId}`

* method

  `GET`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |boardId|Long|조회할 글 번호|O|	

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "글 내용 조회 성공"
          "data": {
                  "boardId": {{Long}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}},
                  "recruitNumber": {{Integer}},
                  "recruitedNumber": {{Integer}},
                  "content": {{String}},
                  "isBookMark": {{Boolean}},
                  "host":{
                      "hostId":{{Long}},
                      "hostName": {{String}},
                      "likes": {{Integer}},
                      "dislikes": {{Integer}}
                  }
          }
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|게시판 조회 성공 메세지||O|
      |data|List|글 정보||O|
      |data.boardId|Long|게시판 번호|1|O|
      |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
      |data.groupStatus|String|게시판 state|"모집중"|O|
      |data.exercise|String|모집 운동 카테고리|"축구"|O|
      |data.city|String|모집 위치|"강남구"|O|
      |data.recruitNumber|Integer|총 모집 인원|3|O|
      |data.recruitedNumber|Integer|현재 모집 인원|2|O| 
      |data.content|String|모집 글 내용|2|O|
      |data.isBookMark|Boolean|북마크 여부|true/false|O|
      |data.host||호스트 정보||O|
      |data.host.hostId|Long|호스트 번호|1|O|
      |data.host.hostName|String|호스트 닉네임|"짹짹"|O|
      |data.host.likes|String|호스트 좋아요 수|2|O|
      |data.host.dislikes|String|호스트 싫어요 수|2|O| 

* fail response

  * 글 번호 param이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "조회할 글 번호가 필요합니다."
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

  * 삭제된 글일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "삭제된 글입니다."
  }
  ```

  * 글 번호가 올바르지 않은 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "글 번호가 올바르지 않습니다."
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


## Delete Post
* url

  `/v1/board/{boardId}`

* method

  `DELETE`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |boardId|Long|삭제할 글 번호|O|	

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "글 삭제 성공"
      }
      ```
  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|200|O|
  |success|boolean|성공 여부|true|O|
  |message|String|글 삭제 성공 메세지||O|

* fail response

  * 글 번호 param이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "삭제할 글 번호가 필요합니다."
  }
  ```

  * 글 호스트 아이디와 사용자 아이디가 다른 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "본인의 글이 아닙니다."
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

  * 삭제된 글일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "삭제된 글입니다."
  }
  ```

  * 글 번호가 올바르지 않은 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "글 번호가 올바르지 않습니다."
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

## Edit Post

* url

  `/v1/board/{{boardId}}`

* method

  `PUT`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|	

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|
  |boardId|Long|수정할 글 번호|O|		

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
          "message": "글 수정 성공",
          "data": {
                  "boardId": {{Long}},
                  "title": {{String}},
                  "groupStatus": {{String}},
                  "exercise": {{String}},
                  "city": {{String}},
                  "recruitNumber": {{Integer}},
                  "recruitedNumber": {{Integer}},
                  "content": {{String}},
                  "isBookMark": {{Boolean}},
                  "host":{
                      "hostId":{{Long}},
                      "hostName": {{String}},
                      "likes": {{Integer}},
                      "dislikes": {{Integer}}
                  }
      }
      ```
  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |status|integer|HTTP STATUS CODE|200|O|
  |success|boolean|성공 여부|true|O|
  |message|String|글 수정 성공 메세지||O|
  |data|List|글 정보||O|
  |data.boardId|Long|게시판 번호|1|O|
  |data.title|String|게시판 제목|"같이 중랑천 달리실 분!"|O|
  |data.groupStatus|String|게시판 state|"모집중"|O|
  |data.exercise|String|모집 운동 카테고리|"축구"|O|
  |data.city|String|모집 위치|"강남구"|O|
  |data.recruitNumber|Integer|총 모집 인원|3|O|
  |data.recruitedNumber|Integer|현재 모집 인원|2|O| 
  |data.content|String|모집 글 내용|2|O|
  |data.isBookMark|Boolean|북마크 여부|true/false|O|
  |data.host||호스트 정보||O|
  |data.host.hostId|Long|호스트 번호|1|O|
  |data.host.hostName|String|호스트 닉네임|"짹짹"|O|
  |data.host.likes|String|호스트 좋아요 수|2|O|
  |data.host.dislikes|String|호스트 싫어요 수|2|O| 

* fail response

  * 글 번호 param이 없는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "수정할 글 번호가 필요합니다."
  }
  ```

  * 글 호스트 아이디와 사용자 아이디가 다른 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "본인의 글이 아닙니다."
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

  * 삭제된 글일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "삭제된 글입니다."
  }
  ```

  * 글 번호가 올바르지 않은 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "글 번호가 올바르지 않습니다."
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

## Create BookMark
### Request

* url

  `/v1/board/bookMark`

* method

  `POST`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|		

* request body
  ```
  {
      "boardId": {{Long}},
      "userId": {{Long}}
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |boardId|Long|북마크 글 아이디||O|
  |userId|Long|유저 아이디||O|

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "북마크가 정상적으로 추가 되었습니다."
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|북마크 추가 성공 메세지||O|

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

  * 삭제된 글일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "삭제된 글입니다."
  }
  ```

  * 글 번호가 올바르지 않은 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "글 번호가 올바르지 않습니다."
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

## Delete BookMark
### Request

* url

  `/v1/board/bookMark/user/{userId}/board/{boardId}`

* method

  `DELETE`

* header

  |method|parameter|Description|Required|
  |-----|----------|-----------|--------|
  |Authorization|{{token}}|access token|O|		

* path params

  |variable|type|Description|Required|
  |-----|----------|-----------|--------|	
  |userId|Long|북마크 해제할 유저 아이디|O|
  |boardId|Long|북마크 해제할 글 번호|O|

### Response

* success response

  * body
      ```
      {
          "status": 200,
          "success": true,
          "message": "북마크가 정상적으로 삭제 되었습니다."
      }
      ```

      |Field|Type|Description|Example|Required|
      |-----|----|-----------|-------|--------|
      |status|integer|HTTP STATUS CODE|200|O|
      |success|boolean|성공 여부|true|O|
      |message|String|북마크 삭제 성공 메세지||O|

* fail response

  * param이 비어 있는 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "조회할 글 번호와 유저 아이디가 필요합니다."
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

  * 삭제된 글일 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "삭제된 글입니다."
  }
  ```

  * 글 번호가 올바르지 않은 경우

  ```
  {
      "status": 400,
      "success": false,
      "message": "글 번호가 올바르지 않습니다."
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
