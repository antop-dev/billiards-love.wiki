회원 정보를 수정한다.

## URL

`PUT` /v1/member



## Request

| 속성명   |  타입  | 필수 | 설명                   |
| -------- | :----: | :--: | ---------------------- |
| nickname | string |  ○   | `AES256` `Base64` 별명 |
| handicap | number |  ○   | 당구 핸디캡            |

```json
{
  "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
  "handicap": 30
}
```

## Response

| 속성명    |  타입  | 필수 | 설명                                 |
| --------- | :----: | :--: | ------------------------------------ |
| id        | number |  ○   | 회원 아이디                          |
| thumbnail | string |  ○   | 회원 이미지 (카카오톡 프로필 썸네일) |
| nickname  | string |  ○   | `AES256` `Base64` 회원 별명          |
| handicap  | string |  ○   | 회원 핸디캡                          |

```json
{
  "id": 22,
  "thumbnail": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
  "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
  "handicap": 30
}
```