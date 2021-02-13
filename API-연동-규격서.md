### 앱(웹) 초기화

클라이언트에서 사용하기 위한 여러 정보들을 서버로부터 받는다.



#### URL

`GET` **/v1/init**



#### Response Body

| 속성명 |  타입  | 필수 | 설명                                                         |
| ------ | :----: | :--: | ------------------------------------------------------------ |
| secretKey | string | ○ | `Base64` 중요 정보 암호화를 위한 키 |
| kakaoKey | string | ○ | `AES256` `Base64` 카카오 Javascript API 키 |
| adsenceKey | string | ○ | `AES256` `Base64` 구글 애드센스 키 |

```json
{
  "secretKey": "X3HIzenT6XvOv0AdB3Y+OHQt098w5U2v4jfGBTbIotc=",
  "kakaoKey": "nzFmBsjLLMB7A6oSdWZLZB/tkh5aWnISD92deT3ihx2vP3WHA75JNcLUINRXddckPBOeeEWxjw==",
  "adSenseKey": "rYtuguVXGwCB4AZyeSEGJTTtxTFMWPslk5WNYC9yrVniVALkUZ+P6c93r10T2iD3/QuD"
}
```



### 카카오 로그인



카카오 Javascript SDK를 이용하여 로그인 후에 서버로 로그인 정보를 알려준다.<br/>
응답으로 서버는 JWT<sup>`JSON Web Token`</sup> 토큰을 발급해준다.<br/>
그 후 이 토큰으로 인증하게 된다.



#### URL

`POST` /v1/logged-in



#### Request Body

| 속성명                |   타입   | 필수 | 설명                                                         |
| --------------------- | :------: | :--: | ------------------------------------------------------------ |
| id                    |  number  |  ○   | 카카오톡 회원번호                                       |
| connectedAt           | datetime |  ○   | 서비스에 [연결](https://developers.kakao.com/docs/latest/ko/kakaologin/common#link-and-unlink) 완료된 시각, UTC<br/>([RFC3339 internet date/time format](https://tools.ietf.org/html/rfc3339)) |
| profile.nickname      |  string  |  ○   | `AES256` `Base64` 닉네임                              |
| profile.imageUrl       |  string  |  ○   | 프로필 이미지 URL<br />640px * 640px 또는 480px * 480px      |
| profile.thumbnailUrl     |  string  |  ○   | 프로필 미리보기 이미지 URL<br />110px * 110px 또는 100px * 100px |
| profile.needsAgreement | boolean  |  ○   | 사용자 동의 시 프로필 제공 가능                              |

```json
{
  "id": 1153472227,
  "connectedAt": "2020-08-17T15:45:04Z",
  "profile": {
    "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
    "imageUrl": "http://k.kakaocdn.net/dn/bkk6...adXLtFTk/img_640x640.jpg",
    "thumbnailUrl": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
    "needsAgreement": false
  }
}
```



#### Response Body

| 속성명 |  타입  | 필수 | 설명                 |
| ------ | :----: | :--: | -------------------- |
| token | string |  ○   | 새로 발급된 JWT 토큰 |
| registered | boolean | ○ | 추가정보 등록 여부 |
| member | `object` | ○ | 회원 정보 |
| member.id | number | ○ | 회원 아이디 |
| member.thumbnail | string | ○ | 회원 이미지 (카카오톡 프로필 썸네일) |
| member.nickname | string | ○ | `AES256` `Base64` 회원 별명<br />추가정보 등록 x : 카카오톡 별명<br />추가정보 등록 o: 회원 병명 |
| member.handicap | number | x | 회원 핸디캡 |

추가정보 등록이 안된 경우

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1...J8cAolXGkyB5RmYwCto1pQwDIqo2w",
  "registered": false,
  "member": {
    "id": 1,
    "thumbnail": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
    "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
  }   
}
```

추가정보 등록이 된 경우

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1...J8cAolXGkyB5RmYwCto1pQwDIqo2w",
  "registered": true,
  "member": {
    "id": 1,
    "thumbnail": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
    "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
    "handicap": 30
  }
}
```

### 회원정보 수정

회원 정보를 수정한다.



#### URL

`PUT` /v1/member



#### Request

| 속성명   |  타입  | 필수 | 설명                   |
| -------- | :----: | :--: | ---------------------- |
| nickname | string |  ○   | `AES256` `Base64` 별명 |
| handicap | number |  ○   | 당구 핸디캡            |

```json
{
  "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
  "handicap": 30
}
```



#### Response

| 속성명    |  타입  | 필수 | 설명                                 |
| --------- | :----: | :--: | ------------------------------------ |
| id        | number |  ○   | 회원 아이디                          |
| thumbnail | string |  ○   | 회원 이미지 (카카오톡 프로필 썸네일) |
| nickname  | string |  ○   | `AES256` `Base64` 회원 별명          |
| handicap  | string |  ○   | 회원 핸디캡                          |

```json
{
  "id": 22,
  "thumbnail": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
  "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
  "handicap": 30
}
```

### 대회 목록 조회

대회 목록을 조회한다.



정렬 순서

| 1순위  | 2순위              | 3순위                          |
| ------ | ------------------ | ------------------------------ |
| 진행중 | 내가 참여한        | 대회 시작일시 <sup>`asc`</sup> |
| 접수중 | 내가 참여하지 않은 | 등록일시 <sup>`desc`</sup>     |
| 중지됨 |                    |                                |
| 종료   |                    |                                |



#### URL

`GET` /api/v1/contests



#### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |



#### Response

| 속성명          |  타입   | 필수 | 설명                                        |
| --------------- | :-----: | :--: | ------------------------------------------- |
| id              | number  |  o   | 대회 아이디                                 |
| name            | string  |  o   | 대회명                                      |
| description     | string  |  o   | 대회 설명                                   |
| start           | object  |  x   | 시작 일시                                   |
| start.date      | string  |  o   | 시작 날짜 (`yyyyMMdd`)                      |
| start.time      | string  |  x   | 시작 시간 (`yyyyMMdd`)                      |
| end             | object  |  x   | 종료일시                                    |
| end.date        | string  |  o   | 종료 날짜 (`yyyyMMdd`)                      |
| end.time        | string  |  x   | 종료 시간 (`yyyyMMdd`)                      |
| state           | object  |  o   | 진행 상태                                   |
| state.code      | string  |  o   | 상태 코드                                   |
| state.name      | string  |  o   | 상태명                                      |
| maxParticipants | number  |  x   | 최대 참가자 (n명)                           |
| participation   | boolean |  o   | 참가 여부 (내가 이 대회에 참가 했는지 여부) |

`200` 정상 응답

```json
[
  {
    "id": 23,
    "name": "2011 리그전",
    "description": "리그전 대회 설명",
    "start": {
      "date": "20210101",
      "time": "000000"
    },
    "end": {
      "date": "20211231",
      "time": "235959"
    },
    "state": {
      "code": 2,
      "name": "진행중"
    },
    "maxParticipants": 128,
    "participation": true
  }
]
```



### 대회 정보 조회

한 건의 대회 정보를 조회한다.



#### URL

`GET` /api/v1/contest/{id}, /api/v1/contest/{id}/info

| 경로 변수 |  타입  | 필수 | 설명        |
| --------- | :----: | :--: | ----------- |
| id        | number |  o   | 대회 아이디 |



#### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |



#### Response

| 속성명          |  타입   | 필수 | 설명                                        |
| --------------- | :-----: | :--: | ------------------------------------------- |
| id              | number  |  o   | 대회 아이디                                 |
| name            | string  |  o   | 대회명                                      |
| description     | string  |  o   | 대회 설명                                   |
| start           | object  |  x   | 시작 일시                                   |
| start.date      | string  |  o   | 시작 날짜 (`yyyyMMdd`)                      |
| start.time      | string  |  x   | 시작 시간 (`yyyyMMdd`)                      |
| end             | object  |  x   | 종료일시                                    |
| end.date        | string  |  o   | 종료 날짜 (`yyyyMMdd`)                      |
| end.time        | string  |  x   | 종료 시간 (`yyyyMMdd`)                      |
| state           | object  |  o   | 진행 상태                                   |
| state.code      | string  |  o   | 상태 코드                                   |
| state.name      | string  |  o   | 상태명                                      |
| maxParticipants | number  |  x   | 최대 참가자 (n명)                           |
| participation   | boolean |  o   | 참가 여부 (내가 이 대회에 참가 했는지 여부) |

`200` 정상 응답

```json
{
  "id": 23,
  "name": "2011 리그전",
  "description": "리그전 대회 설명",
  "start": {
    "date": "20210101",
    "time": "000000"
  },
  "end": {
    "date": "20211231",
    "time": "235959"
  },
  "state": {
    "code": "2",
    "name": "진행중"
  },
  "maxParticipants": 128,
  "participation": true
}
```

### 대회 순위 정보 조회

현재 대회의 순위를 조회한다.



#### URL

`GET` /api/v1/contest/{id}/rank

| 경로 변수 |  타입  | 필수 | 설명        |
| --------- | :----: | :--: | ----------- |
| id        | number |  o   | 대회 아이디 |



#### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |



##### Response

| 속성명               |  타입  | 필수 | 설명          |
| -------------------- | :----: | :--: | ------------- |
| rank                 | number |  o   | 순위          |
| participant          | object |  o   | 참가자        |
| participant.id       | number |  o   | 참가자 아이디 |
| participant.name     | string |  o   | 참가자명      |
| participant.handicap | number |  o   | 참가자 핸디캡 |
| progress             | number |  o   | 진행률 (%)    |
| score                | number |      | 점수          |

`200` 정상 응답

```json
[
  {
    "rank": 1,
    "participant": {
      "id": 321,
      "name": "동네호구",
      "handicap": 22
    },
    "progress": 52,
    "score": 190
  },
  {
    "rank": 2,
    "participant": {
      "id": 334,
      "name": "안탑",
      "handicap": 21
    },
    "progress": 80,
    "score": 185
  }
]
```

### 대회 대진표 조회

**나를 기준**으로 현재 대회의 대진표를 조회한다.

`참가자 번호`로 오름차순 정렬한다.



#### URL

`GET` /api/v1/contest/{id}/matches

| 경로 변수 |  타입  | 필수 | 설명        |
| --------- | :----: | :--: | ----------- |
| id        | number |  o   | 대회 아이디 |



#### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |



#### Response

| 속성명           |  타입   | 필수 | 설명          |
| ---------------- | :-----: | :--: | ------------- |
| id               | number  |  o   | 매칭 아이디   |
| opposite         | object  |  o   | 상대 참가자   |
| opposite.no      | number  |  o   | 참가자 번호   |
| opposite.id      | string  |  o   | 참가자 아이디 |
| opposite.name    | string  |  o   | 참가자명      |
| outcome          | object  |  o   | 결과          |
| outcome.win      | number  |  o   | 승리 수       |
| outcome.lose     | number  |  o   | 패배 수       |
| outcome.withdraw | number  |  o   | 기권 수       |
| confirm          | boolean |  o   | 확정 여부     |

`200` 정상 응답

```json
[
  {
    "id": 3823,
    "opposite": {
      "no": 2,
      "id": 312,
      "name": "홍길동"
    },
    "outcome": {
      "win": 2,
      "lose": 1,
      "withdraw": 0
    },
    "confirm": true
  },
  {
    "id": 3824,
    "opposite": {
      "no": 3,
      "id": 312,
      "name": "배트맨"
    },
    "outcome": {
      "win": 0,
      "lose": 3,
      "withdraw": 0
    },
    "confirm": false
  }
]
```

### 대회 참가

대회에 참가한다.



#### URL

`POST` /api/v1/contest/{id}/participate



#### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |



#### Response

`200` 정상 응답

```json
{
  
}
```

`400` 이미 참가한 대회일 경우

```json
{
  "message": "이미 참가한 대회입니다."
}
```

`400` 접수중이 아닌 대회에 참가한 경우

```json
{
  "message": "참가할 수 없는 대회입니다."
}
```

