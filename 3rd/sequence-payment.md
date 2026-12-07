# US-3 / UC_Payment: Обробка онлайн-оплати

```mermaid
sequenceDiagram
    autonumber
    actor User as RegisteredUser
    participant OC as OrderController
    participant PG as PaymentGateway
    participant DB as Database

    User->>OC: POST /orders/{orderId}/pay
    activate OC

    OC->>DB: getOrder(orderId)
    DB-->>OC: order(status, amountDue)

    alt Статус не PENDING
        OC-->>User: 409 Conflict "Замовлення не очікує оплати"
    else Статус PENDING
        OC->>PG: PaymentSessionRequest(orderId, amountDue)
        PG-->>OC: paymentSessionUrl
        OC-->>User: 302 Redirect to paymentSessionUrl

        User->>PG: enterCardAndConfirm(sessionId)
        PG->>OC: PaymentCallback(sessionId, status)

        alt status == SUCCESS
            OC->>DB: updateOrderStatus(CONFIRMED)
            DB-->>OC: updated
            OC-->>PG: 200 OK
            PG-->>User: сторінка успішної оплати
        else status == FAILED
            OC->>DB: recordPaymentFailure(orderId, error)
            DB-->>OC: failureSaved (статус лишається PENDING)
            OC-->>PG: 200 OK
            PG-->>User: сторінка відхиленої оплати
        end
    end

    deactivate OC
```
