```mermaid
erDiagram
    ACCOUNT ||--o{ USER_CARD : "has"
    ACCOUNT ||--o{ PAYMENT : "makes"
    ACCOUNT ||--o{ PAYMENT_REQUEST : "initiates"

    MERCHANT ||--o{ API_KEY : "generates"
    MERCHANT ||--o{ PAYMENT : "receives"
    MERCHANT ||--o{ PAYMENT_REQUEST : "manages"

    ACCOUNT {
        int8 id PK
        varchar email UK
        varchar password
        varchar status
        timestamp created_at
        timestamp updated_at
    }

    MERCHANT {
        int8 id PK
        varchar email UK
        varchar password
        varchar name
        timestamp created_at
        timestamp updated_at
    }

    USER_CARD {
        int8 id PK
        int8 account_id FK
        bool is_representative
        varchar card_number UK
        varchar expiration_period
        varchar cvc
        varchar card_company
        timestamp created_at
        timestamp updated_at
    }

    PAYMENT {
        int8 id PK
        varchar payment_key
        varchar card_number
        varchar currency
        int8 account_id FK
        int8 merchant_id FK
        varchar payment_type
        varchar order_id
        varchar order_name
        timestamp created_at
        timestamp updated_at
    }

    PAYMENT_REQUEST {
        int8 id PK
        varchar order_id
        varchar order_name
        varchar order_status
        int8 account_id FK
        varchar card_number
        varchar payment_type
        int8 merchant_id FK
        varchar payment_key
        numeric amount
        varchar payment_token
        timestamp request_time
        timestamp created_at
        timestamp updated_at
        varchar merchant_name
    }

    API_KEY {
        int8 id PK
        int8 merchant_id FK
        varchar token UK
        timestamp created_at
        timestamp updated_at
    }

    PAYMENT_TRANSACTION {
        int8 id PK
        varchar payment_key
        numeric amount
        varchar status
        varchar reason
        timestamp requested_at
        timestamp created_at
        timestamp updated_at
    }
```