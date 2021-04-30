## 대회 목록 조회 API

대회 목록을 조회한다.

정렬 순서

| 1순위  | 2순위                          | 3순위 |
| ------ | ------------------------------ | ---- |
| 진행중 |  대회 시작일시 <sup>`asc`</sup> | 등록일시 <sup>`desc`</sup> |
| 접수중      | |
| 중지됨 |                    |                                | |
| 종료   |                    |                                | |

### URL

`GET` /api/v1/contests

### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |

### Response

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
| maxJoiner       | number  |  x   | 최대 참가자 (n명)                           |
| joined          | boolean |  o   | 참가 여부 (내가 이 대회에 참가 했는지 여부) |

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
    "maxJoiner": 128,
    "joined": true
  }
]
```

## 대회 정보 조회 API

대회 정보를 조회한다.

### URL

`GET` /api/v1/contest/{id}

### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |

### Response

| 속성명          |  타입   | 필수 | 설명                                        |
| --------------- | :-----: | :--: | ------------------------------------------- |
| id              | number  |  o   | 대회 아이디                                 |
| name            | string  |  o   | 대회명                                      |
| description     | string  |  o   | 대회 설명                                   |
| start           | object  |  x   | 시작 일시                                   |
| start.date      | string  |  o   | 시작 날짜 (`yyyyMMdd`)                      |
| start.time      | string  |  x   | 시작 시간 (`HHmmss`)                      |
| end             | object  |  x   | 종료일시                                    |
| end.date        | string  |  o   | 종료 날짜 (`yyyyMMdd`)                      |
| end.time        | string  |  x   | 종료 시간 (`HHmmss`)                      |
| state           | object  |  o   | 진행 상태                                   |
| state.code      | string  |  o   | 상태 코드                                   |
| state.name      | string  |  o   | 상태명                                      |
| maxJoiner       | number  |  x   | 최대 참가자 (n명)                           |
| joined          | boolean |  o   | 참가 여부 (내가 이 대회에 참가 했는지 여부) |
| player          | object | x     | 참가자 정보                                |
| player.id       | number | o | 참가자 아이디 |
| player.number   | number | o | 참가자 번호 |
| player.handicap   | number | o | 참가자 핸디캡 |
| player.nickname   | string | o | 참가자 별명 |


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
    "code": 0,
    "name": "진행중"
  },
  "maxJoiner": 128,
  "joined": true,
  "player": {
    "id": 3,
    "number": 10,
    "handicap": 22,
    "nickname": "올인"
  }
}
```

## 대회 등록 API

대회를 등록한다.

대회 등록 후 상태는 `준비중` 상태가 된다.

### URL

`POST` /api/v1/contest



### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |

| 속성명          |  타입  | 필수 | 설명                      |
| --------------- | :----: | :--: | ------------------------- |
| name            | string |  o   | 대회명                    |
| description     | string |  x   | 대회 설명                 |
| start           | object |  x   | 대회 시작 일시            |
| start.date      |  date  |  x   | 대회 시작 일자 `yyyyMMdd` |
| start.time      |  time  |  x   | 대회 시작 시간 `HHmmss`   |
| end             | object |  x   | 대회 종료 일시            |
| end.date        |  date  |  x   | 대회 종료 일자 `yyyyMMdd` |
| end.time        |  time  |  x   | 대회 종료 시간 `HHmmss`   |
| maxParticipants | number |  x   | 최대 참가 인원            |

```json
{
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
  "maxParticipants": 32
}
```



### Response

`201` 성공

| 헤더명   | 타입 | 설명                               |
| -------- | :--: | ---------------------------------- |
| Location | url  | 리소스 링크 `/api/v1/contest/{id}` |

| 속성명          |  타입  | 필수 | 설명                      |
| --------------- | :----: | :--: | ------------------------- |
| id              | number |  o   | 대회 아이디               |
| name            | string |  o   | 대회명                    |
| description     | string |  x   | 대회 설명                 |
| start           | object |  x   | 대회 시작 일시            |
| start.date      |  date  |  x   | 대회 시작 일자 `yyyyMMdd` |
| start.time      |  time  |  x   | 대회 시작 시간 `HHmmss`   |
| end             | object |  x   | 대회 종료 일시            |
| end.date        |  date  |  x   | 대회 종료 일자 `yyyyMMdd` |
| end.time        |  time  |  x   | 대회 종료 시간 `HHmmss`   |
| state           | object |  o   | 진행 상태                 |
| state.code      | string |  o   | 상태 코드                 |
| state.name      | string |  o   | 상태명                    |
| maxParticipants | number |  x   | 최대 참가 인원            |

```json
{
  "id": 1152,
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
    "name": "준비중"
  },
  "maxParticipants": 32
}
```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```

## 대회 정보 수정 API

대회 정보를 수정한다.

`준비중`, `접수중`, `중지` 상태에서만 변경할 수 있다.


### URL

`PUT` /api/v1/contest/{id}


### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |

| 속성명          |  타입  | 필수 | 설명                      |
| --------------- | :----: | :--: | ------------------------- |
| name            | string |  o   | 대회명                    |
| description     | string |  x   | 대회 설명                 |
| start           | object |  x   | 대회 시작 일시            |
| start.date      |  date  |  x   | 대회 시작 일자 `yyyyMMdd` |
| start.time      |  time  |  x   | 대회 시작 시간 `HHmmss`   |
| end             | object |  x   | 대회 종료 일시            |
| end.date        |  date  |  x   | 대회 종료 일자 `yyyyMMdd` |
| end.time        |  time  |  x   | 대회 종료 시간 `HHmmss`   |
| maxJoiner      | number |  x   | 최대 참가 인원            |

```json
{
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
  "maxJoiner": 64
}
```


### Response

`200` 성공

| 속성명          |  타입  | 필수 | 설명                      |
| --------------- | :----: | :--: | ------------------------- |
| id              | number |  o   | 대회 아이디               |
| name            | string |  o   | 대회명                    |
| description     | string |  x   | 대회 설명                 |
| start           | object |  x   | 대회 시작 일시            |
| start.date      |  date  |  x   | 대회 시작 일자 `yyyyMMdd` |
| start.time      |  time  |  x   | 대회 시작 시간 `HHmmss`   |
| end             | object |  x   | 대회 종료 일시            |
| end.date        |  date  |  x   | 대회 종료 일자 `yyyyMMdd` |
| end.time        |  time  |  x   | 대회 종료 시간 `HHmmss`   |
| state           | object |  o   | 진행 상태                 |
| state.code      | string |  o   | 상태 코드                 |
| state.name      | string |  o   | 상태명                    |
| maxJoiner      | number |  x   | 최대 참가 인원            |

```json
{
  "id": 1152,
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
    "name": "준비중"
  },
  "maxJoiner": 32
}
```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```
