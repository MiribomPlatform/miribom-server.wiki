### Resource Representation
```
{
  "userNo": Integer,
  "userId": String,
  "userName": String,
  "mobile": String,
  "email": String,
  "avatar": String,
  "regYmdt": Datetime,
  "updateYmdt": Datetime,
  "deleteReservedYmdt": Datetime
}
```

|Property|Type|Description|Note|
|---|---------|---|---|
|userNo| Integer | 사용자 no | |
|userId| String | 사용자 ID | |
|userName| String | 사용자 이름 | |
|nickName| String | 사용자 닉네임 | writable |
|mobile| String | 전화번호 | writable |
|email| String | 이메일 | writable |
|avatar| String | 이미지 | writable |
|regYmdt| Datetime | 등록일시 | writable |
|updateYmdt| Datetime | 수정일시 | writable |
|deleteReservedYmdt| Datetime | 삭제 예정일시 | |

***

### Methods

#### [create]
사용자 생성
#### [list]
사용자 리스트 조회
#### [get]
사용자 정보 조회
#### [delete]
사용자 삭제
#### [update]
사용자 정보 수정
#### [check]
사용자 체크 (추후 수정)