# User : delete
사용자 no에 맞는 사용자 정보를 삭제한다.
즉시 삭제하지 않으면 삭제 예정 시간을 30일 이후로 설정한다.

## Request
#### Request URL
```
DELETE http://[host]:8080/users/{userNo}
```

#### Path Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
| userNo | Integer | Y | 사용자 NO |


#### Query Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
| userId | String | Y | 사용자 ID<BR>- 삭제하려는 사용자 NO와 일치하는지 확인 사용자의 ID |

## Response
### Success
##### Status 204

### Error
| HTTP Status | Code | Description |
| -------------- | ----- | -------- |
| 403 | NO_PERMISSION | 권한이 없는경우 |
| 404 | NOT FOUND | 사용자 NO에 대한 정보가 존재하지 않을 때 |
