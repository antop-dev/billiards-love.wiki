대회 목록을 조회한다.

정렬 순서

| 1순위  | 2순위              | 3순위                          | 4순위 |
| ------ | ------------------ | ------------------------------ | ---- |
| 진행중 | 내가 참여한        | 대회 시작일시 <sup>`asc`</sup> | 등록일시 <sup>`desc`</sup> |
| 접수중 | 내가 참여하지 않은 |      | |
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