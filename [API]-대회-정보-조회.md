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
    "code": 0,
    "name": "진행중"
  },
  "maxParticipants": 128,
  "participation": true
}
```