# Специфікація процесу: Оформлення замовлення з Trade-In та оплатою

## 1. Опис процесу
Процес описує взаємодію зареєстрованого користувача, внутрішніх сервісів платформи комплектуючих, платіжного шлюзу, сервісу сповіщень і служби доставки під час оформлення замовлення з опційним кредитом Trade-In та подальшою онлайн-оплатою. Окремий пов’язаний процес — подання та оцінка заявки Trade-In менеджером.

## 2. Учасники (Ролі / Пули)
* **RegisteredUser** — ініціює оформлення та оплату.
* **StoreManager** — оцінює заявки Trade-In (`approvedCredit`).
* **Система платформи** (`OrderController`, `TradeInController`, `StockService`, `TradeInService`, `Database`) — перевіряє залишки, застосовує кредит, фіксує ціни, керує статусами.
* **PaymentGateway** — зовнішня система транзакцій і Callback.
* **NotificationService** — email/push про замовлення, оцінку Trade-In, доставку.
* **DeliveryService** — генерація ТТН.

## 3. Обґрунтування вибору форми (BPMN 2.0)
Для опису бізнес-процесів обрано **BPMN 2.0**, оскільки процес охоплює взаємодію незалежних учасників (`RegisteredUser`, `StoreManager`, внутрішні сервіси платформи, `PaymentGateway`, `NotificationService`, `DeliveryService`). Пули та доріжки розмежовують зони відповідальності, потоки повідомлень (`Message Flow`) показують запити, колбеки та сповіщення, а шлюзи (`Exclusive` / `Parallel Gateway` / event-based gateway) — перевірки умов, тайм-аут очікування Callback і паралельні дії після підтвердження оплати.

## 4. Кроки процесу та логіка (checkout + payment)

1. **Початок:** `RegisteredUser` надсилає запит на оформлення замовлення з кошика та опційним `tradeInId`.
2. **Перевірка залишків:** `StockService` звіряє `stockQuantity`.
   * *Нестача:* `400 Bad Request`, склад не змінюється, процес завершується помилкою.
   * *Достатньо:* резервування (зменшення `stockQuantity`).
3. **Trade-In (Exclusive):** якщо передано `tradeInId` — перевірка статусу `APPROVED` і переведення в `APPLIED`; інакше кредит = 0.
4. **Створення замовлення:** збереження `Order` / `OrderItem` із зрізом `unitPrice`, `tradeInCreditApplied`, `amountDue`, статус `PENDING`. Повернення `201 Created`.
5. **Повідомлення 1 (вихідне):** `PaymentSessionRequest` до `PaymentGateway`.
6. **Очікування (event-based gateway):**
   * Callback `PaymentCallback`;
   * тайм-аут — скасування сесії / залишається `PENDING` (або скасування за правилами).
7. **Розгалуження (Exclusive):** оплата успішна?
   * **Ні:** фіксація помилки, статус `PENDING`, сповіщення користувача.
   * **Так:** статус `CONFIRMED`.
8. **Паралельні гілки (Parallel Gateway):**
   * Гілка А: `StatusNotification` через `NotificationService`.
   * Гілка Б: генерація ТТН через `DeliveryService`.
9. **Синхронізація та кінець:** замовлення підтверджено.

### 4.1. Пов’язаний процес: оцінка Trade-In
1. Користувач подає заявку → статус `INSPECTING`.
2. Менеджер вказує `approvedCredit` → статус `APPROVED`.
3. Сповіщення користувача. Заявку можна застосувати на кроці 3 основного процесу.

## 5. Повідомлення

| Відправник | Отримувач | Повідомлення | Реакція / Що далі |
| :--- | :--- | :--- | :--- |
| `OrderController` | `StockService` / `TradeInService` | `ReserveAndApplyRequest` | Перевірка `stockQuantity` та статусу `APPROVED`, резервування залишків. |
| `OrderController` | `PaymentGateway` | `PaymentSessionRequest` | Створення платіжної сесії, очікування Callback або тайм-ауту. |
| `PaymentGateway` | `OrderController` | `PaymentCallback` (Success / Fail) | `CONFIRMED` або фіксація помилки зі статусом `PENDING`. |
| `OrderController` / `TradeInController` | `NotificationService` | `StatusNotification` | Асинхронний лист/push про замовлення, оцінку Trade-In або доставку. |
| `OrderController` | `DeliveryService` | `CreateWaybillRequest` | Генерація ТТН після `CONFIRMED`. |
