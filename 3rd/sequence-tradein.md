# US-4 / UC_TradeIn: Оцінка Trade-In менеджером

```mermaid
sequenceDiagram
    autonumber
    actor User as RegisteredUser
    actor Manager as StoreManager
    participant TC as TradeInController
    participant DB as Database
    participant NS as NotificationService

    User->>TC: POST /trade-in (model, serialNumber, condition, photos)
    activate TC
    TC->>DB: insertTradeInRequest(status=INSPECTING)
    DB-->>TC: tradeInId
    TC-->>User: 201 Created {tradeInId, status=INSPECTING}
    deactivate TC

    Manager->>TC: PATCH /trade-in/{id}/review (approvedCredit)
    activate TC
    TC->>DB: updateTradeIn(approvedCredit, status=APPROVED)
    DB-->>TC: updated
    TC--)NS: StatusNotification(userId, approvedCredit)
    NS-->>TC: accepted
    TC-->>Manager: 200 OK {status=APPROVED}
    deactivate TC
```
