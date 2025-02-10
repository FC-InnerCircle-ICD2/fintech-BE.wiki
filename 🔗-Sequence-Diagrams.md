```mermaid
sequenceDiagram
    participant User
    participant PaymentController
    participant ConfirmPaymentService
    participant SavePaymentApproveService
    participant HttpClient
    participant SSEConnectionPool

    par 1. 결제 요청 POST /api/payment/v1/payments
        User->>PaymentController: POST /api/payment/v1/payments
        PaymentController->>ConfirmPaymentService: Create Payment Request
        ConfirmPaymentService->>HttpClient: Validate Card (8. POST /mock/card/validate)
        HttpClient-->>ConfirmPaymentService: Card Validation Result
        ConfirmPaymentService->>SSEConnectionPool: Establish SSE Connection
        ConfirmPaymentService-->>PaymentController: Payment Created
        PaymentController-->>User: Payment Response
        
    and 2. SSE 연결 GET /api/payment/v1/sse/connect
        User->>PaymentController: GET /api/payment/v1/sse/connect
        PaymentController->>SSEConnectionPool: Establish SSE Connection
        SSEConnectionPool-->>PaymentController: SSE Connection Established
        PaymentController-->>User: SSE Connection Response

   and 6. 결제 인증 POST /api/payment/v1/payments/authentication/simple
	  User->>PaymentController: POST /api/payment/v1/payments/authentication/simple
    PaymentController->>ConfirmPaymentService: Simple Payment Authentication
    ConfirmPaymentService->>HttpClient: Validate Card (8. POST /mock/card/validate)
    HttpClient-->>ConfirmPaymentService: Card Validation Result
    ConfirmPaymentService-->>PaymentController: Simple Payment Authenticated
    PaymentController-->>User: Simple Payment Authentication Response

   and 9. 결제 승인 POST /api/payment/v1/payments/confirm
    User->>PaymentController: 9. POST /api/payment/v1/payments/confirm
    PaymentController->>SavePaymentApproveService: Confirm Payment Request
    SavePaymentApproveService->>HttpClient: Approve Card (7. POST /mock/card/approve)
    HttpClient-->>SavePaymentApproveService: Card Approval Result
    SavePaymentApproveService-->>PaymentController: Payment Approved
    PaymentController-->>User: Payment Approval Response
    
   end
```