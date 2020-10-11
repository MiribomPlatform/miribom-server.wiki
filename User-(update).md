# User : update
사용자 정보를 수정한다.

수정가능한 정보
* 사용자 이름
* 전화번호
* 이메일
* avatar

## Request
#### Request URL
```
PATCH http://[host]:8080/users/{userNo}
```

#### Path Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
| userNo | Integer | Y | 사용자 NO |


#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| userId | String | Y | 사용자 ID |
| userName | String | N | 수정하려는 사용자 이름<br>- 최대: 50자 (한글 25자) |
| mobile | String | N | 수정하려는 전화번호<br>- 최대: 20자 |
| email | String | N | 수정하려는 이메일<br>- 최대: 100자 |
| avatar | String | N | 수정하려는 아바타 이미지 url |

#### Request Example
##### 사용자 생성
```json
{
  "userId" : "ckddn9496",
  "userName" : "손창우",
  "mobile" : "01012345678",
  "email" : "ckddn9496@github.com"
}
```

## Response
### Success
##### Status 200
[User Resource](https://github.com/MiribomPlatform/miribom-server/wiki/User-Resource)

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 403 | NO_PERMISSION | 권한이 없는 경우 |
| 404 | INVALID_PARAMETER | 파라미터가 잘못 전달된 경우 | 