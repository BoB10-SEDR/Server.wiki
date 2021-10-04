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

성공 예제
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
|-|-|

### API Title

**Request Parameters**