# 🔑 API 요청 방법
- 결제 관련 api 요청시 클라이언트를 인증할 API Key가 필요합니다.
- API Key는 상점 클라이언트 회원 가입 및 생성시 (Merchant Entity) 발급되는 `token`입니다.

### 인증 방법
- Basic Authenticaiton은 `:` 문자를 기준으로 username과 password를 구분합니다. -> `username:password`
- pay200 API key 인증시 username 만 사용하지만 Basic Http Authentication 프로토콜 형식에 맞추어 보내주셔야 합니다.
- username에 발급 받은 token을 보내주시면 됩니다.
- `{token}:` 문자열 전체를 base64로 인코딩 한 뒤 헤더에 `Authorization` Basic 문자열과 함께 보내주시면 됩니다.
```
Authorization: Basic base64({token}:)
```
#### postman 사용시
Authorization 탭 -> Auth Type 선택창에서 Basic Auth 선택 -> Username에 발급받은 token 입력 -> Password는 빈칸으로 설정 -> send 버튼을 눌러 request

#### swagger 사용시

![스크린샷 2025-02-04 오전 1 16 26](https://github.com/user-attachments/assets/2fedfe02-0683-464e-b801-e06300e6f18a)
- 우측 초록색 Authorize 버튼 클릭

![스크린샷 2025-02-04 오전 1 16 56](https://github.com/user-attachments/assets/f0c8069c-ba9c-4f6e-8bd8-81cbeab1d276)
- Username에 'pay200' 입력 후 Authorize 눌러 확인 > close 버튼 눌러 완료한 뒤 api 호출하시면 됩니다.

### 개발
- 개발 편의성을 위해 지정된 token으로 보내주시면 인증 에러가 발생하지 않습니다
``` 
token : pay200
Authorization: Basic cGF5MjAwOg==
```

