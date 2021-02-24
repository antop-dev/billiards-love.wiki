대회에 참가한다.


### URL

`POST` /api/v1/contest/{id}/participate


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
  "message": "이미 참가한 대회입니다."
}
```

`400` 접수중이 아닌 대회에 참가한 경우

```json
{
  "code": 400,
  "message": "참가할 수 없는 대회입니다."
}
```