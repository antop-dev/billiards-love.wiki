## 앱(웹) 초기화

`GET` **/v1/init**

앱에서 사용하기 위한 여러 정보들을 서버로부터 받는다.

#### Request Header

| 속성명 |  타입  | 필수 | 설명                                                         |
| ------ | :----: | :--: | ------------------------------------------------------------ |
| X-DEVICE-ID  | string | ○ | [FingerprintJS](https://github.com/fingerprintjs/fingerprintjs)로 추출한 방문자 식별자<sup>`visitor identifier`</sup> |
| X-REQUEST-ID | string | ○ | 서로 약속된 검증 값 |

#### Response Body

| 속성명 |  타입  | 필수 | 설명                                                         |
| ------ | :----: | :--: | ------------------------------------------------------------ |
| appId | string | ○ | 서버에서 만들어주는 앱ID |
| encodeKey | string | ○ | 중요 정보 암호화를 위한 키. 암호화는 `AES256` 사용
| kakaoKey | string | ○ | `암호화` 카카오 앱 Javascript API 키. |

```json
{
  "appId": "539aec2356264124b974e5714765b03e",
  "encodeKey": "a0e9ef5e3dfa461d888ba38fc1c43bb3",
  "kakaoKey": "62db42e87cf5c5ff0809dfe81275df73"
}
```

## 로그인

`POST` **/v1/logged-in**

카카오 Javascript SDK를 이용하여 로그인 후에 서버로 로그인 정보를 알려준다.<br/>
응답으로 서버는 JWT<sup>`JSON Web Token`</sup> 토큰을 발급해준다.<br/>
그 후 이 토큰으로 인증하게 된다.

#### Request Header

| 속성명 |  타입  | 필수 | 설명                                                         |
| ------ | :----: | :--: | ------------------------------------------------------------ |
| X-DEVICE-ID  | string | ○ | 초기화 때 생성한 방문자 식별자 |
| X-APP-ID | string | ○ | 서버로부터 받은 앱ID |

#### Request Body

| 속성명                |   타입   | 필수 | 설명                                                         |
| --------------------- | :------: | :--: | ------------------------------------------------------------ |
| id                    |  number  |  ○   | 회원번호                                                     |
| connectedAt           | datetime |  ○   | 서비스에 [연결](https://developers.kakao.com/docs/latest/ko/kakaologin/common#link-and-unlink) 완료된 시각, UTC<br/>([RFC3339 internet date/time format](https://tools.ietf.org/html/rfc3339)) |
| profile.nickname      |  string  |  ○   | 닉네임                                                       |
| profile.imageUrl       |  string  |  ○   | 프로필 이미지 URL<br />640px * 640px 또는 480px * 480px      |
| profile.thumbnailUrl     |  string  |  ○   | 프로필 미리보기 이미지 URL<br />110px * 110px 또는 100px * 100px |
| profile.needsAgreement | boolean  |  ○   | 사용자 동의 시 프로필 제공 가능                              |

```json
{
  "id": 1153472227,
  "connectedAt": "2020-08-17T15:45:04Z",
  "profile": {
    "nickname": "안탑",
    "imageUrl": "http://k.kakaocdn.net/dn/bkk64C/btqGrzN7K7q/Vtxax4A3keb4hjadXLtFTk/img_640x640.jpg",
    "thumbnailUrl": "http://k.kakaocdn.net/dn/bkk64C/btqGrzN7K7q/Vtxax4A3keb4hjadXLtFTk/img_110x110.jpg",
    "needsAgreement": false
  }
}
```

#### Response Body

| 속성명 |  타입  | 필수 | 설명                 |
| ------ | :----: | :--: | -------------------- |
| token | string |  ○   | 새로 발급된 JWT 토큰 |
| first | boolean | ○ | 처음 가입 여부 |

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJ2ZWxvcGVydC5jb20iLCJleHAiOiIxNDg1MjcwMDAwMDAwIiwiaHR0cHM6Ly92ZWxvcGVydC5jb20vand0X2NsYWltcy9pc19hZG1pbiI6dHJ1ZSwidXNlcklkIjoiMTEwMjgzNzM3MjcxMDIiLCJ1c2VybmFtZSI6InZlbG9wZXJ0In0.WE5fMufM0NDSVGJ8cAolXGkyB5RmYwCto1pQwDIqo2w"
}
```