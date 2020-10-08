# Restaurant : list (by userNo)
사용자 NO에 대한 레스토랑 리스트를 가져온다

## Request
#### Request URL
```
GET http://[host]:8080/restaurants
```

#### Query Parameters
| Name | Type | Mandatory | Description |
| ---- | ---- | --------- |------------ |
| userNo | Integer | Y | 사용자 NO |


#### Request Body
| Name | Type | Mandatory | Description |
| ---- | ---- | --------- | ----------- |

## Response
### Success
##### Status 200
[Restaurant Resource](https://github.com/MiribomPlatform/miribom-server/wiki/Restaurant-Resource) list

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 400 | INVALID_PARAMETER | 존재하지 않는 사용자 |