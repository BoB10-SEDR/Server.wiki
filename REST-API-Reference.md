# REST API Reference
- Version : 1.0.0

## 예시 (line api 문석 작성 참고)
### Summary
|Members|Descriptions|
|-|-|
|**GET** /user/{user_id}|[사용자 정보 조회](#사용자-정보-조회-GET-/user/{user_id})|

### 사용자 정보 조회 GET /user/{user_id}

**Request Parameters**

주어진 아이디(user_id)의 사용자 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 error 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|id|string|파라미터로 수신한 user_id|
|name|string|사용자의 이름|
|image|object|사용자의 사진이 저장된 URL|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 공용 응답 필드를 참고하십시오.

|Filed|Type|Description|
|-|-|-|
|id|string|파라미터로 수신한 user_id|
|name|string|사용자의 이름|
|image|object|사용자의 사진이 저장된 URL|

**성공 예제**

```json
{
  "id" : "my-user-id",
  "name" : "myname",
  "images" : "http://open.server.ip/profile/000/272/272211.jpg"
}
```

## 메인
### Summary
|Members|Descriptions|
|-|-|
|**GET** /devices/count|[전체 장비 개수 조회](#전체-장비-개수-GET-/devices/count)|

***

### 전체 장비 개수 조회 GET /devices/count

**Request Parameters**

스마트 환경 구성에 사용되어진 전체 장비 개수를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환하며, 요청 처리 중 발생한 오류는 응답 객체의 errors 필드에 나타납니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다. 

|Filed|Type|Description|
|-|-|-|
|total_count|INTEGER|스마트환경에 사용되어진 전체 장비 개수 ex) 30개|

**성공 예제**

```json
{
 "message" : "SUCCESS",
 "errors" : [],
 "outputs" : [
   { "total_count" : 30 },
  ]
}
```

## Status Code
API 호출 후 다음과 같은 HTTP status code가 반환됩니다. 
|Status Code|Description|
|-|-|
|200 OK|성공적인 요청|
|201 OK|200과 달리 요청에 성공하고, 새로운 리소소를 만든 경우 응답|
|202 OK|클라리언트 요청을 받은 후, 요청은 유효하나 서버가 아직 처리하지 않은 경우에 응답 `비동기 작업`|
|204 No Content|응답 body가 필요 없는 자원 삭제 요청(DELETE)같은 경우 응답한|
|400 Bad Request|클라이언트 요청이 미리 정의된 파라미터의 요구사항을 위반한 경우|
|401 Unauthorized|유효하지 않은 인증|
|403 Forbidden|인가되지 않은 요청|
|404 Not Found|찾을 수 없음|
|405 Method Not Allowd|제공하지 않는 메소드 사용 시|
|429 Too Many  Requests|너무 많은 요청 발생 시|
|500 Internal Server Error|서버 내부 오류|


## Responses

요청이 발생했을 때 다음과 같은 JSON 형식으로 반환됩니다.

|Filed|Type|Description|
|-|-|-|
|message|string|성공 또는 에러에 대한 정보를 포함하는 메시지. [messages](#Message)|
|outputs|object|성공적인 응답 결과|
|errors.message|string|에러 세부 사항 [Detail of the error](#Detail-of-the-error)|
|errors.property |string|에러가 발생한 위치|

Example Error Response
```json
{
   "message":"The request body has 2 error(s)",
   "outputs" : [],
   "errors":[
      {
         "message":"May not be empty",
         "property":"messages[0].text"
      },
      {
         "message":"Must be one of the following values: [text, image, video, audio, location, sticker, template, imagemap]",
         "property":"messages[1].type"
      }
   ]
}
```
## Message
JSON 응답의 Message 속성에서 발견되는 주요 오류 메시지는 다음과 같습니다.

|Message|Description|
|-|-|
|The request body has X error(s)|An error was found in the JSON data of the request body. The number of errors is displayed for "X". Further details are shown in the details[].message and details[].property properties.|


## Detail of the error

JSON 응답의 details[].message 속성에서 발견되는 오류의 세부 정보는 다음과 같습니다.

|Message|Description|
|-|-|
|`AUDIENCE_GROUP_CAN_NOT_UPLOAD_STATUS_EXPIRED`|This audience can't be used because it's been more than 180 days (15,552,000 seconds) since this audience was created.|