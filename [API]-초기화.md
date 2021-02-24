## Description

클라이언트에서 사용하기 위한 여러 정보들을 서버로부터 받는다.

## URL

`GET` /api/v1/init

## Response

| 속성명 |  타입  | 필수 | 설명                                                         |
| ------ | :----: | :--: | ------------------------------------------------------------ |
| secretKey | string | ○ | `Base64` 중요 정보 암호화를 위한 키 |
| kakaoKey | string | ○ | `AES256` `Base64` 카카오 Javascript API 키 |
| adsenceKey | string | ○ | `AES256` `Base64` 구글 애드센스 키 |

```json
{
  "secretKey": "X3HIzenT6XvOv0AdB3Y+OHQt098w5U2v4jfGBTbIotc=",
  "kakaoKey": "nzFmBsjLLMB7A6oSdWZLZB/tkh5aWnISD92deT3ihx2vP3WHA75JNcLUINRXddckPBOeeEWxjw==",
  "adSenseKey": "rYtuguVXGwCB4AZyeSEGJTTtxTFMWPslk5WNYC9yrVniVALkUZ+P6c93r10T2iD3/QuD"
}
```