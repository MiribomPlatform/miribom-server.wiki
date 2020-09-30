### Resource Representation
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

|Property|Type|Description|Note|
|---|---------|---|---|
|restaurantNo| Integer | 레스토랑 no | |
|restaurantName| String | 레스토랑 이름 | writable |
|address| String | 주소 | writable |
|mobile| String | 전화번호 | writable |
|foodType| Integer | 음식점 타입 | writable |
|image| String | 이미지 주소 | writable |
|welcomeMessage| String | 레스토랑 인사말 | writable |
|regYmdt| Datetime | 등록일시 | |
|updateYmdt| Datetime | 수정일시 | |
|deleteReservedYmdt| Datetime | 삭제 예정일시 | |

***

### Methods

#### [create](https://github.com/MiribomPlatform/miribom-server/wiki/Restaurant-(create))
레스토랑 생성
#### [list]
레스토랑 리스트 조회
#### [get]
레스토랑 조회
#### [delete]
레스토랑 삭제
#### [update]
레스토랑 수정
#### [check]
레스토랑 접근 권한 체크 (추후 수정)
#### [check-list]
레스토랑 접근 권한 체크 (추후 수정)