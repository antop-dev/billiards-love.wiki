참가한 대회에 참가 취소한다.


### URL

`POST` /api/v1/contest/{id}/cancelParticipation


### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | `카카오 로그인` API 응답으로 받은 JWT 토큰값 |


### Response

`200` 정상 응답

```json
{
  
}
```

`400` 이미 참가한 대회일 경우

```json
{
  "code": 400,
  "message": "참가하지 않은 대회입니다."
}
```

`404` 대회가 없을 경우

```json
{
  "code": 404,
  "message": "대회를 찾을 수 없습니다."
}
```