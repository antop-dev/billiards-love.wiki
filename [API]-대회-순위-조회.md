현재 대회의 순위를 조회한다.

### URL

`GET` /api/v1/contest/{id}/rank

| 경로 변수 |  타입  | 필수 | 설명        |
| --------- | :----: | :--: | ----------- |
| id        | number |  o   | 대회 아이디 |


### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |


### Response

| 속성명               |  타입  | 필수 | 설명                   |
| -------------------- | :----: | :--: | ---------------------- |
| rank                 | number |  o   | 순위                   |
| participant          | object |  o   | 참가자                 |
| participant.id       | number |  o   | 참가자 아이디          |
| participant.name     | string |  o   | 참가자명               |
| participant.handicap | number |  o   | 참가자 핸디캡          |
| progress             | number |  o   | 진행률 (%)             |
| score                | number |      | 점수                   |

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