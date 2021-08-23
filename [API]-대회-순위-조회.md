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
| id                 | number |  o   | 선수 아이디        |
| number            | number |  x   | 선수 번호                 |
| handicap       | number |  o   | 선수 핸디캡          |
| nickname     | string |  o   | 선수명               |
| rank | number |  x   | 랭킹          |
| score                | number |  x    | 점수                   |

`200` 정상 응답

```json
[
  {
    "id": 1,
    "number": 1,
    "handicap": 22,
    "nickname": "안탑",
    "rank": 1,
    "score": 150
  },
  {
    "id": 2,
    "number": 2,
    "handicap": 24,
    "nickname": "띠용",
    "rank": 2,
    "score": 40
  },
  {
    "id": 3,
    "number": 3,
    "handicap": 26,
    "nickname": "잼미니",
    "rank": 3,
    "score": 10
  },
  {
    "id": 4,
    "number": 4,
    "handicap": 28,
    "nickname": "인디",
    "score": 20
  },
  {
    "id": 5,
    "number": 5,
    "handicap": 30,
    "nickname": "춘향이",
    "score": 30
  }
]
```