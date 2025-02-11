```mermaid
erDiagram
    BaseEntity {
        LocalDateTime createdAt
        LocalDateTime updatedAt
    }

    AccountEntity {
        UUID id
        String name
    }

    MerchantEntity {
        String id
        String username
        String password
        String token
        String name
    }

    PaymentEntity {
        Long id
        String paymentKey
        String cardNumber
        String currency
        Long accountId
        String merchantId
        PaymentType paymentType
        String orderId
        String orderName
    }

    PaymentRequestEntity {
        Long id
        String orderId
        String orderName
        String orderStatus
        Long accountId
        String cardNumber
        PaymentType paymentType
        String merchantId
        String paymentKey
        BigDecimal amount
        String paymentToken
        LocalDateTime requestTime
    }

    TransactionEntity {
        Long id
        String paymentKey
        BigDecimal amount
        TransactionStatus status
        String reason
        LocalDateTime requestedAt
    }

    UserCardEntity {
        Long id
        Long accountId
        Boolean isRepresentative
        String cardNumber
        String expirationPeriod
        String cvc
    }
```

```