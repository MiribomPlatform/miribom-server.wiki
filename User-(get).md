# User : get
사용자 no에 맞는 사용자 정보를 가져온다.

## Request
#### Request URL
```
GET http://[host]:8080/users/[userNo]
```

#### Path Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
| userNo | Integer | Y | 사용자 NO |


#### Query Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
|  |  |  |  |

#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
|  |  |  |  |

## Response
### Success
##### Status 200
[User Resource](https://github.com/MiribomPlatform/miribom-server/wiki/User-Resource)

### Error
| HTTP Status | Code | Description |
| -------------- | ----- | -------- |
| 404 | NOT FOUND | 사용자 NO에 대한 정보가 존재하지 않을 때 |
