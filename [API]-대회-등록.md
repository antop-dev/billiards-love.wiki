# 대회 등록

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
