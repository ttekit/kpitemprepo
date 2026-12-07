# BPMN (Mermaid): оформлення та оплата з Trade-In

У зразковій репі процес збережено як `process.bpmn` + PNG. Нижче — читабельна схема пулів і повідомлень мовою **Mermaid**. Канонічний BPMN 2.0 для Camunda / [bpmn.io](https://bpmn.io/) — у файлі `process.bpmn`.

## Основний процес (US-1 / US-2 / US-3)

```mermaid
flowchart TB
    subgraph UserPool["Пул: RegisteredUser"]
        U_Start((Початок))
        U_Submit[Надіслати оформлення<br/>кошик + tradeInId?]
        U_Pay[Ввести картку та<br/>підтвердити оплату]
        U_GetNotify[Отримати статус / ТТН]
        U_EndOk((Кінець: успіх))
        U_EndErr((Кінець: помилка))
    end

    subgraph Platform["Пул: Система платформи"]
        P_Recv[Прийняти запит замовлення]
        P_Stock{stockQuantity<br/>достатньо?}
        P_Reserve[Резерв складу]
        P_TI{tradeInId<br/>і APPROVED?}
        P_Apply[Застосувати кредит APPLIED]
        P_Zero[Кредит = 0]
        P_Create[Зберегти Order + OrderItem<br/>PENDING, зріз ціни]
        P_Wait{{Callback або тайм-аут}}
        P_Pay{Оплата<br/>SUCCESS?}
        P_Fail[Зафіксувати помилку<br/>статус PENDING]
        P_Conf[Статус CONFIRMED]
        P_ParSplit((+))
        P_Notify[StatusNotification]
        P_TTN[Створити ТТН]
        P_ParJoin((+))
        P_EndOk((Кінець процесу))
        P_EndStock((Кінець: 400 нестача))
        P_EndPay((Кінець: оплата не пройшла))
    end

    subgraph Gateway["Пул: PaymentGateway"]
        G_Session[Створити платіжну сесію]
        G_Charge[Списати / відхилити]
        G_Cb[Надіслати PaymentCallback]
    end

    U_Start --> U_Submit
    U_Submit -.->|замовлення| P_Recv
    P_Recv --> P_Stock
    P_Stock -->|ні| P_EndStock
    P_EndStock -.->|400 Bad Request| U_EndErr
    P_Stock -->|так| P_Reserve --> P_TI
    P_TI -->|так| P_Apply --> P_Create
    P_TI -->|ні| P_Zero --> P_Create
    P_Create -.->|201 Created| U_Pay
    P_Create -.->|PaymentSessionRequest| G_Session
    G_Session --> G_Charge
    U_Pay -.-> G_Charge
    G_Charge --> G_Cb
    G_Cb -.->|PaymentCallback| P_Wait
    P_Wait -->|тайм-аут / FAIL| P_Fail --> P_EndPay
    P_EndPay -.-> U_EndErr
    P_Wait -->|SUCCESS| P_Pay
    P_Pay -->|так| P_Conf --> P_ParSplit
    P_ParSplit --> P_Notify
    P_ParSplit --> P_TTN
    P_Notify --> P_ParJoin
    P_TTN --> P_ParJoin
    P_ParJoin --> P_EndOk
    P_Notify -.->|StatusNotification| U_GetNotify --> U_EndOk
```

## Пов’язаний процес оцінки Trade-In (US-4)

```mermaid
flowchart LR
    subgraph User["RegisteredUser"]
        T_Start((Початок))
        T_Submit[Подати заявку:<br/>модель, SN, стан, фото]
        T_Wait[Чекати оцінку]
        T_Got[Отримати approvedCredit]
        T_End((Кінець))
    end

    subgraph Platform2["Система / TradeInController"]
        T_Save[Зберегти INSPECTING]
        T_Update[Оновити APPROVED]
        T_Mail[StatusNotification]
    end

    subgraph Manager["StoreManager"]
        T_Review[Оглянути / діагностика]
        T_Credit[Вказати approvedCredit]
    end

    T_Start --> T_Submit
    T_Submit -.-> T_Save
    T_Save -.->|201 Created| T_Wait
    T_Save -.-> T_Review --> T_Credit
    T_Credit -.-> T_Update --> T_Mail
    T_Mail -.-> T_Got --> T_End
```
