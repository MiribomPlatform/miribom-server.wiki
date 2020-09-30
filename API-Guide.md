# Request
JSON 응답만 지원하므로 Request Header에 아래의 내용을 반드시 추가해야한다.
```
Accept : application/json
```

Body에 파라미터 전달시(POST, PATCH, DELETE) JSON 형식이므로 아래 헤더를 추가해야한다.
```
Content-Type : application/json
```


# Response
### 성공
Http Status Code가 2xx 이며, 각 API별 JSON 형식의 응답을 반환한다.
예)
```
{
    "code" : "00",
    "message" : "SUCCESS"
    "result" : {
        ...각 api별 JSON 응답
    }
}
```

### 실패
HTTP Status Code가 2xx 이외의 경우는 아래 형식의 JSON으로 반환된다.

|Name|Type|Description|
|-----|------|---------------|
| code | String | Error code |
| message | String | Error message |

예)
```
{
    "code" : "INVALID_PARAMETER",
    "message" : "name is missing"
}
```
#### Common Error Code

아래 오류는 모든 API에서 발생할 수 있으며, API 개별 발생 가능한 에러는 각 API 페이지를 참고한다.

| HTTP Status | code | message |
|---|---|---|
| 400 | BAD_REQEUEST | bad request |
| 401 | UNAUTHORIZED | authentication failed |
| 403 | FORBIDDEN | forbidden |
| 403 | LIMIT_EXCEDEED | limit exceeded |
| 404 | NOT_FOUND | not found |
| 405 | METHOD_NOT_ALLOWED | method not allowed |
| 406 | NOT_ACCEPTABLE | not acceptable |
| 409 | CONFLICT | conflict or duplicate  |
| 429 | TOO_MANY_REQUESTS | too many requests |
| 500 | INTERNAL_SERVER_ERROR | internal server error |
| 503 | SERVICE_UNAVAILABLE | service unavailable |
| 400 | INVALID_PARAMETER | invalid parameter[ : detail] |
