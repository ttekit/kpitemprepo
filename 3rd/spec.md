## 1. Сценарій: Успішне оформлення замовлення з Trade-In

### Учасники взаємодії (Об'єкти / Компоненти):
* **`RegisteredUser` (Актор):** ініціює оформлення з кошика та опційним `tradeInId`.
* **`OrderController` (Контролер):** бізнес-логіка створення замовлення.
* **`StockService` (Сервіс складу):** перевіряє та резервує `stockQuantity`.
* **`TradeInService` (Сервіс обміну):** перевіряє статус `APPROVED` і переводить заявку в `APPLIED`.
* **`Database` (СУБД):** `User`, `Category`, `Component`, `Order`, `OrderItem`, `TradeInRequest`.
* **`NotificationService` (Зовнішній сервіс):** асинхронне підтвердження.

### Кроки виконання (Steps):
1. `RegisteredUser` надсилає запит на оформлення замовлення з товарів у кошику та опціонального `tradeInId`.
2. `OrderController` викликає `StockService` для перевірки наявності та зменшення `stockQuantity` у `Database`.
3. За наявності `tradeInId` `OrderController` викликає `TradeInService`: перевірка статусу `APPROVED` і переведення заявки у `APPLIED`.
4. `OrderController` зберігає `Order` і `OrderItem` із зафіксованими `unitPrice`, `tradeInCreditApplied` та `amountDue` (`status = PENDING`).
5. `OrderController` ініціює асинхронну відправку підтвердження через `NotificationService`.
6. Система повертає `201 Created` з деталями замовлення та сумою до сплати.

---

## 2. Сценарій: Помилка оформлення через нестачу товару

### Учасники взаємодії:
* **`RegisteredUser`**
* **`OrderController`**
* **`StockService`**
* **`Database`**

### Кроки виконання:
1. `RegisteredUser` намагається оформити замовлення на кількість комплектуючої, що перевищує `stockQuantity`.
2. `StockService` звіряє залишок у `Database` і фіксує нестачу **без** зміни даних на складі.
3. `OrderController` відхиляє запит і повертає `400 Bad Request` («Недостатньо товару на складі»).

---

## 3. Сценарій: Обробка онлайн-оплати

### Учасники взаємодії:
* **`RegisteredUser`**
* **`OrderController`**
* **`PaymentGateway`**
* **`Database`**

### Кроки виконання:
1. `RegisteredUser` ініціює онлайн-оплату (повна сума або залишок після Trade-In).
2. `OrderController` перевіряє статус у `Database`: якщо статус не `PENDING`, повертає `409 Conflict` («Замовлення не очікує оплати»).
3. Якщо статус `PENDING`, система створює платіжну сесію та перенаправляє користувача до `PaymentGateway`.
4. `RegisteredUser` вводить реквізити картки та підтверджує платіж у `PaymentGateway`.
5. Callback від `PaymentGateway`:
   * *Успішно:* статус замовлення оновлюється на `CONFIRMED`.
   * *Відхилено:* фіксується помилка оплати, замовлення лишається `PENDING`.
6. `OrderController` повертає результат операції клієнту.

---

## 4. Сценарій: Оцінка Trade-In менеджером

### Учасники взаємодії:
* **`RegisteredUser`**
* **`StoreManager`**
* **`TradeInController`**
* **`Database`**
* **`NotificationService`**

### Кроки виконання:
1. `RegisteredUser` подає заявку (модель, серійний номер, стан, фото); `TradeInController` зберігає запис зі статусом `INSPECTING` (`201 Created`).
2. `StoreManager` перевіряє заявку та вказує `approvedCredit`.
3. `TradeInController` оновлює `TradeInRequest` (`APPROVED`) і викликає `NotificationService`.
