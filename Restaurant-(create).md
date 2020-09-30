# Restaurant: create
레스토랑 생성

### URL
> POST `http:{host}:8080/restaurant/new`

### 
```
{
  "restaurantNo": Integer,
  "restaurantName": String,
  "address": String,
  "mobile": String,
  "foodType": Integer,
  "image": String,
  "welcomeMessage": String,
  "regYmdt": Datetime,
  "updateYmdt": Datetime,
  "deleteReservedYmdt": Datetime
}
```

|이름|필수 여부|설명|
|---|---------|---|
|restaurantNo| Y | 레스토랑 no |
|restaurantName| Y | 레스토랑 이름 |
|address| Y | 주소 |
|mobile| Y | 전화번호 |
|foodType| Y | 음식점 타입 <BR> 0: KOREAN <BR> 1: JAPANESE<BR> 2: CHINESE<BR> 3: WESTERN |
|image| N | 이미지 주소 (링크) |
|welcomeMessage| N | 레스토랑 안내 문구 |
|regYmdt| Y | 등록 날짜 |
|updateYmdt| Y | 수정 날짜 |
|deleteReservedYmdt| Y | 삭제 예정 일시 |

***

### 관련 API

* create
  * 생성
* list
  * 리스트 조회
* get
  * 조회
* delete
  * 삭제
* update
  * 수정
* check
  * 권한 체크 (추후 수정)