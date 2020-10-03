# User : create
사용자 정보를 생성 한다

## Request
#### Request URL
```
POST http://[host]:8080/users/new
```

#### Query Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
|  |  |  |  |


#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| userId | String | Y | 사용자 ID |
| userName | String | Y | 사용자 이름<br>- 최대: 50자 (한글 25자) |
| mobile | String | Y | 전화번호<br>- 최대: 20자 |
| email | String | Y | 이메일<br>- 최대: 100자 |
| avatar | String | N | 이미지 주소 (링크)<BR>S3 스토리지 생성 이후 추가 |

#### Request Example
##### 사용자 생성
```json
{
  "userId" : "ckddn9496",
  "userName" : "손창우",
  "mobile" : "01012345678",
  "email" : "ckddn9496@github.com",
  "avatar" : "https://...imageUrl...",
}
```

## Response
### Success
##### Status 201
[User Resource](https://github.com/MiribomPlatform/miribom-server/wiki/User-Resource)

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 409 | CONFLICT | 이미 동일한 userId가 존재 하는 경우 |