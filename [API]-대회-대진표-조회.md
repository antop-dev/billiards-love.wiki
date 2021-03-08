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
| opponent         | object  |  o   | 상대 참가자   |
| opponent.id      | string  |  o   | 상대 참가자 아이디 |
| opponent.no      | number  |  o   | 상대 참가자 번호   |
| opponent.nickname    | string  |  o   | 상대 참가자명 (별명)      |
| result           | array  |  o   | 경기 결과<br>          |
| confirmed | boolean |  o   | 확정 여부<br>관리자가 경기 경과를 확정 했는지 여부.<br>이 값이 `true`이면 결과 수정 불가.     |

`200` 정상 응답

```json
[
  {
    "id": 3823,
    "opponent": {
      "no": 2,
      "id": 312,
      "nickname": "홍길동"
    },
    "result": [
      "WIN",
      "LOSE",
      "LOSE"
    ],
    "confirm": true
  },
  {
    "id": 3824,
    "opposite": {
      "no": 3,
      "id": 312,
      "nickname": "배트맨"
    },
    "outcome": [
      "NONE",
      "NONE",
      "NONE"
    ],
    "confirm": false
  }
]
```