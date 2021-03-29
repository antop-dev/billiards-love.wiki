## 대회 오픈 API

상태를 `접수중`으로 변경한다.

참가자들은 참가할 수 있다.


### URL

`POST` /api/v1/contest/{id}/open


### Request

| 헤더명        |  타입  | 설명                                                         |
| ------------- | :----: | ------------------------------------------------------------ |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |


### Response

`200` 성공

```json
{
}
```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```

## 대회 시작 API

대회를 시작(재시작)한다.



### URL

`POST` /api/v1/contest/{id}/start

### Request

| 헤더명        |  타입  | 설명                                         |
| ------------- | :----: | -------------------------------------------- |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |


### Response

`200` 성공

```json
{

}
```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```

`404` 해당 대회가 없는 경우

```json
{
  "code": 404,
  "message": "대회가 없습니다."
}
```

`400` 이미 시작한 대회

```json
{
  "code": 400,
  "message": "이미 시작한 대회입니다."
}
```

## 대회 중지 API

대회를 중지한다.

### URL

`POST` /api/v1/contest/{id}/stop

### Request

| 헤더명        |  타입  | 설명                                                         |
| ------------- | :----: | ------------------------------------------------------------ |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |

| 속성명 |  타입  | 필수 | 설명           |
| ------ | :----: | :--: | -------------- |
| reason | string |  x   | 대회 중지 사유 |



### Response

`200` 성공

```json
{

}
```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```

`404` 해당 대회가 없는 경우

```json
{
  "code": 404,
  "message": "대회가 없습니다."
}
```

`400` 이미 중지한 대회

```json
{
  "code": 400,
  "message": "이미 중지한 대회입니다."
}
```

## 대회 종료 API

대회를 종료한다.

### URL

`POST` /api/v1/contest/{id}/end

### Request

| 헤더명        |  타입  | 설명                                                         |
| ------------- | :----: | ------------------------------------------------------------ |
| Authorization | string | [카카오 로그인 API](https://github.com/antop-dev/billiards-love/wiki/%5BAPI%5D-%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8) 응답으로 받은 JWT 토큰값 |


### Response

`200` 성공

```json
{

}
```

`403` **관리자 권한이 없는 사용자**가 요청한 경우

```json
{
  "code": 403,
  "message": "권한이 없습니다."
}
```

`404` 해당 대회가 없는 경우

```json
{
  "code": 404,
  "message": "대회가 없습니다."
}
```

`400` 이미 중지한 대회

```json
{
  "code": 400,
  "message": "이미 종료된 대회입니다."
}
```