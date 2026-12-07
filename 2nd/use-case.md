# Діаграма прецедентів (Use Case)

У зразковій репі використовується PlantUML (`.puml`). Тут — еквівалент **Mermaid**, який рендериться на GitHub.

```mermaid
flowchart LR
    User["Користувач"]
    RegisteredUser["Registered User"]
    StoreManager["Store Manager / Admin"]

    PaymentGateway{{"Payment Gateway"}}
    NotificationService{{"Notification Service"}}
    DeliveryService{{"Delivery Service"}}

    User --> RegisteredUser
    User --> StoreManager

    subgraph Platform["Онлайн-платформа комплектуючих (Trade-In)"]
        UC_Catalog["UC_Catalog<br/>Переглядати каталог"]
        UC_Builds["UC_Builds<br/>Керувати збірками"]
        UC_Checkout["UC_Checkout<br/>Оформити замовлення"]
        UC_CheckStock["UC_CheckStock<br/>Перевірити залишки"]
        UC_ApplyTradeIn["UC_ApplyTradeIn<br/>Застосувати кредит Trade-In"]
        UC_Payment["UC_Payment<br/>Оплатити замовлення"]
        UC_Notify["UC_Notify<br/>Надіслати сповіщення"]
        UC_TradeIn["UC_TradeIn<br/>Подати / оцінити Trade-In"]
        UC_ManageCatalog["UC_ManageCatalog<br/>Вести каталог"]
        UC_ManageStock["UC_ManageStock<br/>Керувати складом"]
        UC_UpdateStatus["UC_UpdateStatus<br/>Оновлювати статуси"]
        UC_Delivery["UC_Delivery<br/>Сформувати ТТН"]
    end

    RegisteredUser --> UC_Catalog
    RegisteredUser --> UC_Builds
    RegisteredUser --> UC_Checkout
    RegisteredUser --> UC_Payment
    RegisteredUser --> UC_TradeIn

    UC_Checkout -.->|include| UC_CheckStock
    UC_Checkout -.->|extend| UC_ApplyTradeIn
    UC_Payment -.->|include| UC_Checkout
    UC_Payment -.->|include| UC_Notify
    UC_TradeIn -.->|include| UC_Notify
    UC_Payment -.->|extend| UC_Delivery

    UC_Payment --> PaymentGateway
    UC_Notify --> NotificationService
    UC_Delivery --> DeliveryService

    StoreManager --> UC_ManageCatalog
    StoreManager --> UC_ManageStock
    StoreManager --> UC_UpdateStatus
    StoreManager --> UC_TradeIn
```
