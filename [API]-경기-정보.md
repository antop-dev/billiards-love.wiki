# 경기 목록(대진표) 조회

**나를 기준**으로 현재 대회의 대진표를 조회한다.

`참가자 번호`로 오름차순 정렬한다.

#### 경기 결과<sup>`result`</sup>에 대한 설명

정상적인 경기 결과

* `NONE`: 결과가 입력되지 않음 (기본값)
* `WIN`: 승리
* `LOSE`: 패배

두 참가자의 분쟁에 의해서 경기가 진행이 되지 않았을 경우

* `ABSTENTION`: 참가자가 경기를 포기
* `HOLD`: 참가자가 경기를 할 의사가 있음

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
| opponent.id      | number  |  o   | 상대 참가자 아이디 |
| opponent.no      | number  |  o   | 상대 참가자 번호   |
| opponent.nickname    | string  |  o   | 상대 참가자명 (별명)      |
| result           | array  |  o   | 경기 결과         |
| closed | boolean |  o   | 확정 여부<br>관리자가 경기 경과를 확정 했는지 여부.<br>이 값이 `true`이면 결과 수정 불가.     |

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
    "closed": true
  },
  {
    "id": 3824,
    "opponent": {
      "no": 3,
      "id": 312,
      "nickname": "배트맨"
    },
    "result": [
      "NONE",
      "NONE",
      "NONE"
    ],
    "closed": false
  }
]
```


# 경기 정보 조회

한 경기<sup>`match`</sup>에 대한 정보를 조회 한다.

현재 로그인한 회원에 따라서 상대방이 결정된다.

예)  `A` 참가자와 `B` 참가자가 경기하는  `10`번 경기를 조회할 경우 

1. `A` 참가자가 조회 시 상대방은 `B`가 된다.
2. `B` 참가자가 조회 시 상대방은 `A`가 된다.

`closed`가 `true`이면 알반 참가자는 UI에서 수정이 불가능하다.

### URL

`GET` /api/v1/match/{id}


### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |



### Response

| 속성명            | 타입    | 필수 | 설명               |
| ----------------- | ------- | :--: | ------------------ |
| id                | number  |  O   | 경기 아이디        |
| opponent          | object  |  O   | 상대 참가자        |
| opponent.id       | number  |  O   | 상대 참가자 아이디 |
| opponent.no       | number  |  O   | 상대 참가자 번호   |
| opponent.nickname | string  |  O   | 상대 참가자 닉네임 |
| result            | array   |  O   | 경기 결과          |
| closed         | boolean |  O   | 확정 여부          |

`200` 정상 응답

```json
{
  "id": 13,
  "me": {
    "id": 123,
    "no": 1,
    "nickname": "안탑"
  },
  "opponent": {
    "id": 124,
    "no": 3,
    "nickname": "홍길동"
  },
  "result": [
    "WIN",
    "LOSE",
    "NONE"
  ],
  "closed": false
}
```

`400` 내가 참가하지 않은 대회일 경우

```json
{
  "code": 400,
  "message": "참가하지 않은 대회입니다."
}
```

`400` 내가 참여하지 않은 경기일 경우

```json
{
  "code": 400,
  "message": "잘못된 접근입니다."
}
```

`404` 대회가 없을 경우

```json
{
  "code": 404,
  "message": "대회를 찾을 수 없습니다."
}
```

`404` 경기가 없을 경우

```json
{
  "code": 404,
  "message": "경기를 찾을 수 없습니다."
}
```