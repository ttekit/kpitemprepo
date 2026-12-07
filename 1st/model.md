# ER-модель: PC Parts Shop (Trade-In)

```mermaid
erDiagram
    USER {
        string id PK
        string email
        string fullName
        string phoneNumber
        string role
        date createdAt
    }

    CATEGORY {
        string id PK
        string name
        string description
    }

    COMPONENT {
        string id PK
        string categoryId FK
        string title
        string description
        string brand
        string condition
        float price
        number stockQuantity
    }

    ORDER {
        string id PK
        string userId FK
        string tradeInRequestId FK
        number totalAmount
        number tradeInCreditApplied
        number amountDue
        string status
        date createdAt
    }

    ORDER_ITEM {
        string id PK
        string orderId FK
        string componentId FK
        number quantity
        float unitPrice
    }

    TRADE_IN_REQUEST {
        string id PK
        string userId FK
        string orderId FK
        string model
        string serialNumber
        string condition
        string photoUrls
        number approvedCredit
        string status
        date createdAt
    }

    USER ||--o{ ORDER : places
    USER ||--o{ TRADE_IN_REQUEST : submits
    CATEGORY ||--o{ COMPONENT : contains
    ORDER ||--|{ ORDER_ITEM : includes
    COMPONENT ||--o{ ORDER_ITEM : ordered_in
    TRADE_IN_REQUEST |o--o| ORDER : applied_to
```
