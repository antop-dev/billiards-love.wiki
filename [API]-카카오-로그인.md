카카오 Javascript SDK를 이용하여 로그인 후에 서버로 로그인 정보를 알려준다.

응답으로 서버는 JWT<sup>`JSON Web Token`</sup> 토큰을 발급해준다.

그 후 이 토큰으로 인증하게 된다.

### URL

`POST` /api/v1/logged-in


### Request

| 속성명                |   타입   | 필수 | 설명                                                         |
| --------------------- | :------: | :--: | ------------------------------------------------------------ |
| id                    |  number  |  ○   | 카카오톡 회원번호                                       |
| connectedAt           | datetime |  ○   | 서비스에 [연결](https://developers.kakao.com/docs/latest/ko/kakaologin/common#link-and-unlink) 완료된 시각, UTC<br/>([RFC3339 internet date/time format](https://tools.ietf.org/html/rfc3339)) |
| profile.nickname      |  string  |  ○   | `AES256` `Base64` 닉네임                              |
| profile.imageUrl       |  string  |  ○   | 프로필 이미지 URL<br />640px * 640px 또는 480px * 480px      |
| profile.thumbnailUrl     |  string  |  ○   | 프로필 미리보기 이미지 URL<br />110px * 110px 또는 100px * 100px |
| profile.needsAgreement | boolean  |  ○   | 사용자 동의 시 프로필 제공 가능                              |

```json
{
  "id": 1153472227,
  "connectedAt": "2020-08-17T15:45:04Z",
  "profile": {
    "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
    "imageUrl": "http://k.kakaocdn.net/dn/bkk6...adXLtFTk/img_640x640.jpg",
    "thumbnailUrl": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
    "needsAgreement": false
  }
}
```

### Response

| 속성명 |  타입  | 필수 | 설명                 |
| ------ | :----: | :--: | -------------------- |
| token | string |  o   | 새로 발급된 JWT 토큰 |
| registered | boolean | o | 추가정보 등록 여부 |
| member | `object` | o | 회원 정보 |
| member.id | number | o | 회원 아이디 |
| member.thumbnail | string | o | 회원 이미지 (카카오톡 프로필 썸네일) |
| member.nickname | string | o | `AES256` `Base64` 회원 별명<br />추가정보 등록 x : 카카오톡 별명<br />추가정보 등록 o: 회원 병명 |
| member.handicap | number | x | 회원 핸디캡 |

추가정보 등록이 안된 경우

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1...J8cAolXGkyB5RmYwCto1pQwDIqo2w",
  "registered": false,
  "member": {
    "id": 1,
    "thumbnail": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
    "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
  }   
}
```

추가정보 등록이 된 경우

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1...J8cAolXGkyB5RmYwCto1pQwDIqo2w",
  "registered": true,
  "member": {
    "id": 1,
    "thumbnail": "http://k.kakaocdn.net/dn/bkk6...4hjadXLtFTk/img_110x110.jpg",
    "nickname": "8ZO0iIP53UneKgSvRg5SUIH24X2l/aKG/rtvp+CH5AJRTw==",
    "handicap": 30
  }
}
```