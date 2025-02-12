`/api/v1/p/user/**` 
API 사용 시 Swagger 에 아래 토큰 (만료 기간이 없는 토큰임)값을 넣어야 회원 API 사용 가능

`eyJhbGciOiJIUzM4NCJ9.eyJ1c2VySWQiOiIyOTM4NDc1NjIzNDI4NzQyMzkiLCJyb2xlIjoiUk9MRV9BRE1JTiIsImlhdCI6MTczOTI4NzQzN30.jigVOsC46oOlpheh57VVa22P6LTo8lE7SCRuspTI5KaI63QB0u7pUSrvl2GftF_t`

![스크린샷 2025-02-12 오후 8 38 26](https://github.com/user-attachments/assets/9c9ddc61-8f85-45ef-ad5f-f40e557afb17)

### Spring 에서 사용 시
@Authentication Handler 로 AccountDetail 데이터 조회 가능
![스크린샷 2025-02-12 오후 9 26 28](https://github.com/user-attachments/assets/c838aeed-24dc-4a2b-8e4c-9db6254fe18a)

### 전체 curl 샘플

> ```bash
> curl -X 'POST' \
>   'http://localhost:10001/api/v1/p/user/authentication' \
>   -H 'accept: application/json;charset=UTF-8' \
>   -H 'Authorization: Bearer eyJhbGciOiJIUzM4NCJ9.eyJ1c2VySWQiOiIyOTM4NDc1NjIzNDI4NzQyMzkiLCJyb2xlIjoiUk9MRV9BRE1JTiIsImlhdCI6MTczOTI4NzQzN30.jigVOsC46oOlpheh57VVa22P6LTo8lE7SCRuspTI5KaI63QB0u7pUSrvl2GftF_t







