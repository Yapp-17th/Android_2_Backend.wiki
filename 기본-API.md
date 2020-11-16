- [Address City List](#address-city-list)
  * [Request](#request)
  * [Response](#response)
- [Exercise List](#exercise-list)
  * [Request](#request-1)
  * [Response](#response-1)
- [User Type Tag List](#user-type-tag-list)
  * [Request](#request-2)
  * [Response](#response-2)
- [Board Report Type List](#board-report-type-list)
  * [Request](#request-3)
  * [Response](#response-3)
- [User Report Type List](#user-report-type-list)
  * [Request](#request-4)
  * [Response](#response-4)

## Base URL

`http://18.215.230.51:8080`

## Address City List
![image](https://user-images.githubusercontent.com/46469385/97825548-56e63680-1d02-11eb-8dd9-a79b5b63b6e4.png)

### Request

* url

  `http://13.124.197.125/api/base-service/v1/address/city`

* method

  `GET`

### Response

* success response

  ```
  {
      "result": {
          "type": "city",
          "status": 200,
          "message": "거주 지역 리스트 조회 성공",
          "data": [
              {
                  "id": 1,
                  "name": "강남구" 
              },
              {
                  "id": 2,
                  "name": "강동구"
              },
              ...   
          ]
      },
      "error": null
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |result.type|String|list type|"city"|O|
  |result.status|Integer|HTTP status code|200|O|
  |result.message|String|||O|
  |result.data|list||[{"id": 1,"name": "강남구"},{"id": 2,"name": "강동구"}, ...]|O|
  |result.data.id|Integer|위치 타입 아이디|1|O|
  |result.data.name|String|위치 타입 이름|"강남구"|O|


* fail response

  * 서버 내부 오류

  ```
  {
      "result": null,
      "error":{
          "type": "city",
          "status": 500,
          "message": "서버 내부 오류"
      }
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |error.type|String|list type|"city"|O|
  |error.status|Integer|HTTP status code|500|O|
  |error.message|String|에러 메세지||O|


## Exercise List
![image](https://user-images.githubusercontent.com/46469385/97825510-328a5a00-1d02-11eb-8ad0-0f9484cc7f5b.png)

### Request

* url

  `http://13.124.197.125/api/base-service/v1/exercise`

* method

  `GET`

### Response

* success response

  ```
  {
      "result": {
          "type": "exercise",
          "status": 200,
          "message": "운동 목록 리스트 조회 성공",
          "data": [ 
              {
                  "id": 1,
                  "name": "축구" 
              },
              {
                  "id": 2,
                  "name": "농구"
              },
              ... 
          ]
      },
      "error": null
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |result.type|String|list type|"exercise"|O|
  |result.status|Integer|HTTP status code|200|O|
  |result.message|String|||O|
  |result.data|list||[{"id": 1,"name": "축구"},{"id": 2,"name": "농구"}, ...]|O|
  |result.data.id|Integer|운동 타입 아이디|1|O|
  |result.data.name|String|운동 타입 이름|"농구"|O|

* fail response

  ```
  {
      "result": null,
      "error": {
          "type": "exercise",
          "status": 500,
          "message": "서버 내부 오류"
      }
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |error.type|String|list type|"exercise"|O|
  |error.status|Integer|HTTP status code|500|O|
  |error.message|String|에러 메세지||O|

## User Type Tag List
![image](https://user-images.githubusercontent.com/46469385/97825585-73826e80-1d02-11eb-99c9-bbc94e1082ee.png)

### Request

* url

  `http://13.124.197.125/api/base-service/v1/user/tag`

* method

  `GET`

### Response

* success response

  ```
  {
      "result": {
          "type": "userTag",
          "status": 200,
          "message": "유저 태그 리스트 조회 성공",
          "data": [ 
              {
                  "id": 1,
                  "name": "빡겜러" 
              },
              {
                  "id": 2,
                  "name": "즐겜러"
              },
              ... 
          ]
      },
      "error": null
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |result.type|String|list type|"userTag"|O|
  |result.status|Integer|HTTP status code|200|O|
  |result.message|String|||O|
  |result.data|list||[{"id": 1,"name": "빡겜러"},{"id": 2,"name": "즐겜러"}, ...]|O|
  |result.data.id|Integer|유저 타입 아이디|1|O|
  |result.data.name|String|유저 타입 이름|"빡겜러"|O|

* fail response

  ```
  {
      "result": null,
      "error": {
          "type": "userTag",
          "status": 500,
          "message": "서버 내부 오류"
      }
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |error.type|String|list type|"userTag"|O|
  |error.status|Integer|HTTP status code|500|O|
  |error.message|String|에러 메세지||O|

## Board Report Type List
![image](https://user-images.githubusercontent.com/46469385/97825619-90b73d00-1d02-11eb-9ff5-e08b7bea850c.png)

### Request

* url

  `http://13.124.197.125/api/base-service/v1/board/report/type`

* method

  `GET`

### Response

* success response

  ```
  {
      "result": {
          "type": "boardReportType",
          "status": 200,
          "message": "게시판 신고 타입 리스트 조회 성공",
          "data": [ 
              {
                  "id": 1,
                  "name": "욕설 및 악의성 내용이 포함돼있어요" 
              },
              {
                  "id": 2,
                  "name": "선정적인 내용이 포함돼있어요"
              },
              ... 
          ]
      },
      "error": null
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |result.type|String|list type|"boardReportType"|O|
  |result.status|Integer|HTTP status code|200|O|
  |result.message|String|||O|
  |result.data|list||[{"id": 1,"name": "욕설 및 악의성 내용이 포함돼있어요"},{"id": 2,"name": "선정적인 내용이 포함돼있어요"}, ...]|O|
  |result.data.id|Integer|신고 타입 아이디|1|O|
  |result.data.name|String|신고 타입 이름|"욕설 및 악의성 내용이 포함돼있어요"|O|

* fail response

  ```
  {
      "result": null,
      "error": {
          "type": "boardReportType",
          "status": 500,
          "message": "서버 내부 오류"
      }
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |error.type|String|list type|"boardReportType"|O|
  |error.status|Integer|HTTP status code|500|O|
  |error.message|String|에러 메세지||O|

## User Report Type List
![image](https://user-images.githubusercontent.com/46469385/97825648-a62c6700-1d02-11eb-821a-b4dab7ce6453.png)

### Request

* url

  `http://13.124.197.125/api/base-service/v1/user/report/type`

* method

  `GET`

### Response

* success response

  ```
  {
      "result": {
          "type": "userReportType",
          "status": 200,
          "message": "사용자 신고 타입 리스트 조회 성공",
          "data": [ 
              {
                  "id": 1,
                  "name": "중간에 연락이 두절됐어요" 
              },
              {
                  "id": 2,
                  "name": "활동에 참여하지 않았어요"
              },
              ... 
          ]
      },
      "error": null
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |result.type|String|list type|"userReportType"|O|
  |result.status|Integer|HTTP status code|200|O|
  |result.message|String|||O|
  |result.data|list||[{"id": 1,"name": "중간에 연락이 두절됐어요"},{"id": 2,"name": "활동에 참여하지 않았어요"}, ...]|O|
  |result.data.id|Integer|신고 타입 아이디|1|O|
  |result.data.name|String|신고 타입 이름|"중간에 연락이 두절됐어요"|O|

* fail response

  ```
  {
      "result": null,
      "error": {
          "type": "userReportType",
          "status": 500,
          "message": "서버 내부 오류"
      }
  }
  ```

  |Field|Type|Description|Example|Required|
  |-----|----|-----------|-------|--------|
  |error.type|String|list type|"userReportType"|O|
  |error.status|Integer|HTTP status code|500|O|
  |error.message|String|에러 메세지||O|
