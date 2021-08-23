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
| startDate      | string  |  o   | 시작 날짜 (`yyyy-MM-dd`)                      |
| startTime      | string  |  x   | 시작 시간 (`HH:mm:ss`)                      |
| endDate        | string  |  o   | 종료 날짜 (`yyyy-MM-dd`)                      |
| endTime        | string  |  x   | 종료 시간 (`HH:mm:ss`)                      |
| stateCode      | string  |  o   | 상태 코드                                   |
| stateName      | string  |  o   | 상태명                                      |
| maxJoiner       | number  |  x   | 최대 참가자 (n명)                           |
| player          | object |  x   | 내 선수 정보 (내가 이 대회에 참여하지 않았다면 null) |
| player.id       | number |  o   | 선수 아이디 |
| player.no       | number |  x   | 선수 번호 (참가 번호) |
| player.nickname | string |  o   | 선수 닉네임 |
| player.handicap | number |  o   | 참가 핸디캡 |
| player.rank | number |  x   | 순위 |
| player.score | number |  x   | 점수 |

`200` 정상 응답

```json
[
  {
    "id": 1,
    "title": "2021 리그전",
    "description": "2021.01.01~",
    "startDate": "2021-01-01",
    "startTime": "00:00:00",
    "endDate": "2021-12-30",
    "endTime": "23:59:59",
    "maxJoiner": 32,
    "stateCode": "0",
    "stateName": "PROCEEDING",
    "player": {
      "id": 2,
      "number": 2,
      "handicap": 24,
      "nickname": "띠용",
      "rank": 2,
      "score": 40
    }
  },
  {
    "id": 2,
    "title": "2022 리그전",
    "description": "2021.05.01~",
    "startDate": "2021-01-01",
    "startTime": "00:00:00",
    "endDate": "2022-12-30",
    "endTime": "23:59:59",
    "maxJoiner": 128,
    "stateCode": "1",
    "stateName": "ACCEPTING"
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
| startDate      | string  |  o   | 시작 날짜 (`yyyy-MM-dd`)                      |
| startTime      | string  |  x   | 시작 시간 (`HH:mm:ss`)                      |
| endDate        | string  |  o   | 종료 날짜 (`yyyy-MM-dd`)                      |
| endTime        | string  |  x   | 종료 시간 (`HH:mm:ss`)                      |
| stateCode      | string  |  o   | 상태 코드                                   |
| stateName      | string  |  o   | 상태명                                      |
| maxJoiner       | number  |  x   | 최대 참가자 (n명)                           |
| player          | object |  x   | 내 선수 정보 (내가 이 대회에 참여하지 않았다면 null) |
| player.id       | number |  o   | 선수 아이디 |
| player.no       | number |  x   | 선수 번호 (참가 번호) |
| player.nickname | string |  o   | 선수 닉네임 |
| player.handicap | number |  o   | 참가 핸디캡 |
| player.rank | number |  x   | 순위 |
| player.score | number |  x   | 점수 |


`200` 정상 응답

```json
{
  "id": 1,
  "title": "2021 리그전",
  "description": "2021.01.01~",
  "startDate": "2021-01-01",
  "startTime": "00:00:00",
  "endDate": "2021-12-30",
  "endTime": "23:59:59",
  "maxJoiner": 32,
  "stateCode": "0",
  "stateName": "PROCEEDING",
  "player": {
    "id": 2,
    "number": 2,
    "handicap": 24,
    "nickname": "띠용",
    "rank": 2,
    "score": 40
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
| startDate      |  date  |  x   | 대회 시작 일자 `yyyy-MM-dd` |
| startTime      |  time  |  x   | 대회 시작 시간 `HH:mm:ss`   |
| endDate        |  date  |  x   | 대회 종료 일자 `yyyy-MM-dd` |
| endTime        |  time  |  x   | 대회 종료 시간 `HH:mm:ss`   |
| maxJoiner | number |  x   | 최대 참가 인원            |

```json
{
  "title": "2021 리그전",
  "description": "리그전 대회 설명",
  "startDate": "2021-01-01",
  "startTime": "00:00:00",
  "endDate": "2021-12-31",
  "endTime": "23:59:59",
  "maxJoiner": 32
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
| startDate      |  date  |  x   | 대회 시작 일자 `yyyy-MM-dd` |
| startTime      |  time  |  x   | 대회 시작 시간 `HH:mm:ss`   |
| end.date        |  date  |  x   | 대회 종료 일자 `yyyy-MM-dd` |
| end.time        |  time  |  x   | 대회 종료 시간 `HH:mm:ss`   |
| stateCode      | string |  o   | 상태 코드                 |
| stateName      | string |  o   | 상태명                    |
| maxJoiner | number |  x   | 최대 참가 인원            |

```json
{
  "id": 7,
  "title": "2021 리그전",
  "description": "리그전 대회 설명",
  "startDate": "2021-01-01",
  "startTime": "00:00:00",
  "endDate": "2021-12-31",
  "endTime": "23:59:59",
  "maxJoiner": 32,
  "stateCode": "2",
  "stateName": "PREPARING"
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
| startDate      |  date  |  x   | 대회 시작 일자 `yyyy-MM-dd` |
| startTime      |  time  |  x   | 대회 시작 시간 `HH:mm:ss`   |
| endDate        |  date  |  x   | 대회 종료 일자 `yyyy-MM-dd` |
| endTime        |  time  |  x   | 대회 종료 시간 `HH:mm:ss`   |
| maxJoiner      | number |  x   | 최대 참가 인원            |

```json
{
  "title": "2021 리그전 수정",
  "description": "리그전 대회 수정",
  "startDate": "2021-01-01",
  "startTime": "00:00:00",
  "endDate": "2021-12-31",
  "endTime": "23:59:59",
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
| startDate      |  date  |  x   | 대회 시작 일자 `yyyy-MM-dd` |
| startTime      |  time  |  x   | 대회 시작 시간 `HH:mm:ss`   |
| endDate        |  date  |  x   | 대회 종료 일자 `yyyy-MM-dd` |
| endTime        |  time  |  x   | 대회 종료 시간 `HH:mm:ss`   |
| stateCode      | string |  o   | 상태 코드                 |
| stateName      | string |  o   | 상태명                    |
| maxJoiner      | number |  x   | 최대 참가 인원            |

```json
{
  "id": 5,
  "title": "2021 리그전 수정",
  "description": "리그전 대회 수정",
  "startDate": "2021-01-01",
  "startTime": "00:00:00",
  "endDate": "2021-12-31",
  "endTime": "23:59:59",
  "maxJoiner": 64,
  "stateCode": "3",
  "stateName": "STOPPED"
}

```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```
