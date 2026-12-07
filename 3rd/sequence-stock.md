# US-2 / UC_CheckStock: Помилка оформлення через нестачу товару

```mermaid
sequenceDiagram
    autonumber
    actor User as RegisteredUser
    participant OC as OrderController
    participant SS as StockService
    participant DB as Database

    User->>OC: POST /orders (cartItems)
    activate OC

    OC->>SS: checkStock(items)
    activate SS
    SS->>DB: getStockQuantities(componentIds)
    DB-->>SS: stockQuantities

    alt Запитувана кількість > залишок
        SS-->>OC: StockUnavailable(componentId, requested, available)
        Note over SS,DB: stockQuantity не змінюється
        OC-->>User: 400 Bad Request "Недостатньо товару на складі"
    else Товару достатньо
        SS-->>OC: StockAvailable
        OC-->>User: продовження оформлення
    end

    deactivate SS
    deactivate OC
```
