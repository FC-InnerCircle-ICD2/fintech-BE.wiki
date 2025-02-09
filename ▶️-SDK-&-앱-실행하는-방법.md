1. 사용하는 PC에 node.js를 설치해주세요

2. git clone https://github.com/FC-InnerCircle-ICD2/fintech-FE-SDK

3. fintech-FE-SDK 폴더로 진입 후 npm install
(yarn 있으신 분들은 yarn install 권장)

.env
VITE_API_URL=http://localhost:5173/

4. npm run dev 혹은 yarn dev 실행

5. 브라우저에서 localhost:5173 접속

6. 결제하기 버튼 누르면 QR 코드 생성됨 (3초 후에 사라짐)
6-1. 모바일 버전 보고 싶으시면 개발자도구를 켜신 후 모바일 버전으로 만드 신 후에 새로고침 하시면 딥링크 버전 실행됨

https://pay-200.vercel.app/