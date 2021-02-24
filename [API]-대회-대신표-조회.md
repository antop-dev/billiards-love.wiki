**나를 기준**으로 현재 대회의 대진표를 조회한다.

`참가자 번호`로 오름차순 정렬한다.

### URL

`GET` /api/v1/contest/{id}/matches

| 경로 변수 |  타입  | 필수 | 설명        |
| --------- | :----: | :--: | ----------- |
| id        | number |  o   | 대회 아이디 |


### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |


### Response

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