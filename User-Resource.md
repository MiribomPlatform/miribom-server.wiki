# User
사용자 Entity

### Resource Representation
```
{
  "userNo": Integer,
  "userId": Integer,
  "userName": String,
  "mobile": String,
  "avatar": String,
  "regYmdt": Datetime,
  "updateYmdt": Datetime,
  "deleteReservedYmdt": Datetime
}
```

|이름|필수 여부|설명|
|---|---------|---|
|userNo| Y | 사용자 no |
|userId| Y | 사용자 ID |
|userName| Y | 사용자 이름 |
|mobile| Y | 전화번호 |
|avatar| N | 이미지 주소 (링크) 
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