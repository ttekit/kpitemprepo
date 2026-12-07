# US-1 / UC_Checkout: Успішне оформлення замовлення з Trade-In

```mermaid
sequenceDiagram
    autonumber
    actor User as RegisteredUser
    participant OC as OrderController
    participant SS as StockService
    participant TS as TradeInService
    participant DB as Database
    participant NS as NotificationService

    User->>OC: POST /orders (cartItems, tradeInId?)
    activate OC

    OC->>SS: reserveStock(cartItems)
    activate SS
    SS->>DB: checkStockQuantities(componentIds)
    DB-->>SS: stockQuantities
    SS->>DB: decrementStockQuantities(items)
    DB-->>SS: stockUpdated
    SS-->>OC: reservationConfirmed
    deactivate SS

    opt tradeInId передано
        OC->>TS: applyApprovedCredit(tradeInId)
        activate TS
        TS->>DB: getTradeIn(tradeInId)
        DB-->>TS: status=APPROVED, approvedCredit
        TS->>DB: updateTradeInStatus(APPLIED)
        DB-->>TS: updated
        TS-->>OC: creditApplied(approvedCredit)
        deactivate TS
    end

    OC->>DB: saveOrder(Order, OrderItems, unitPrice snapshot, tradeInCreditApplied)
    DB-->>OC: orderSaved(orderId, status=PENDING, amountDue)

    opt Асинхронне підтвердження
        OC--)NS: sendOrderConfirmationAsync(orderId, email)
        NS-->>OC: accepted
    end

    OC-->>User: 201 Created {orderId, amountDue}
    deactivate OC
```
