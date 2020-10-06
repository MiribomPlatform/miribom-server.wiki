# Restaurant : create
레스토랑을 생성 한다

## Request
#### Request URL
```
POST http://[host]:8080/restaurants/new
```

#### Query Parameters
| Name | Type | Mandatory | Description |
| -------------- | ------- | -------- |------------------ |
| userNo | Integer | Y | 사용자 NO |


#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| restaurantName | String | Y | 레스토랑 이름 |
| address | String | Y | 레스토랑 주소<br>- 최대: 100자 (한글 50자) |
| mobile | String | Y | 전화번호<br>- 최대: 20자 |
| foodType | Integer | Y | 음식점 타입 <BR> 0: KOREAN <BR> 1: JAPANESE<BR> 2: CHINESE<BR> 3: WESTERN |
| image | String | N | 이미지 주소 (링크)<BR>S3 스토리지 생성 이후 추가 |
| welcomeMessage | String | N | 레스토랑 인사말 |

#### Request Example
##### 하동관 레스토랑 생성
```json
{
  "restaurantName" : "하동관 코엑스몰직영점",
  "address" : "서울 강남구 영동대로 513 코엑스몰 B1 J101",
  "mobile" : "025515959",
  "foodType" : "0",
  "image" : "https://...imageUrl...",
  "welcomeMessage" : "안녕하세요 하동관 코엑스몰점입니다"
}
```
##### 이미지와 인사말이 없을 경우
```json
{
  "restaurantName" : "하동관 코엑스몰직영점",
  "address" : "서울 강남구 영동대로 513 코엑스몰 B1 J101",
  "mobile" : "025515959",
  "foodType" : "0",
  "image" : "https://...imageUrl...",
  "welcomeMessage" : "안녕하세요 하동관 코엑스몰점입니다"
}
```

## Response
### Success
##### Status 201
[Restaurant Resource](https://github.com/MiribomPlatform/miribom-server/wiki/Restaurant-Resource)

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 409 | CONFLICT | 이미 동일한 레스토랑을 갖고 있는 경우 |