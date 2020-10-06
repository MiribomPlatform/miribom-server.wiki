# User : checkId
사용자 ID에 대하여 중복 여부를 체크한다.

## Request
#### Request URL
```
GET http://[host]:8080/users/checkId
```

#### Query Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
| userId | String | Y | 사용자 ID |


#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
|  |  |  |  |

## Response
### Success
##### Status 200
```
{
    "userId": "ckddn9496",
    "exist": true
}
```

### Error
| HTTP Status | Code | Description |
|---|---|---|
