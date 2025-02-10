# ☁️ Infrastructure
- 최종 수정일 : 2025.02.10

## history

![aws_architecture](https://github.com/user-attachments/assets/669fb229-4d2f-46b6-8682-8cb2bc72e820)

## 특징
### 네트워크 아키텍처
- 이중화 안정성을 위해 Zone을 2개로 분리
- Public Subnet
  - API Gateway, ALB(Application Load Balancer), NAT Gateway를 배치하여 외부 요청을 처리
- Private Subnet
  - DB 서버 구축

### 서버 인프라 구성
- Docker 컨테이너 기반으로 애플리케이션을 실행
- 개발 환경과 운영 환경의 일관성을 유지
- 배포의 유연성을 확보
- EC2 인스턴스에서 직접 Docker를 실행하여 컨테이너를 배포하는 방식을 선택

### 추후 개선 방향
- AWS ECS나 Kubernetes(EKS) 같은 관리형 서비스를 활용


