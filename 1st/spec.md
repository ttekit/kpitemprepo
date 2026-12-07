# 1. Intention
Розробити логічну модель даних для онлайн-платформи купівлі, продажу та обміну (Trade-In) нових і вживаних комп’ютерних комплектуючих. Модель підтримує каталог із категоріями та станом товару, резервування залишків (`stockQuantity`), оформлення замовлень із фіксацією ціни (`OrderItem.unitPrice`) та кредиту Trade-In (`Order.tradeInCreditApplied`), а також зберігання історії покупок і заявок на обмін.

# 2. Entities and attributes

1. **User (Користувач)**
   - `id` *[PK, string]*: Ідентифікатор
   - `email` *[string, unique]*: Електронна пошта
   - `fullName` *[string]*: ПІБ
   - `phoneNumber` *[string]*: Номер телефону
   - `role` *[string]*: Роль (`REGISTERED_USER`, `STORE_MANAGER`)
   - `createdAt` *[date]*: Дата реєстрації

2. **Category (Категорія)**
   - `id` *[PK, string]*: Ідентифікатор
   - `name` *[string]*: Назва (CPU, GPU, RAM, SSD, PSU, Case, Motherboard)
   - `description` *[string]*: Опис категорії

3. **Component (Комплектуюча)**
   - `id` *[PK, string]*: Ідентифікатор
   - `categoryId` *[FK -> Category.id, string]*: Категорія
   - `title` *[string]*: Назва (наприклад, "AMD Ryzen 7 7800X3D")
   - `description` *[string]*: Опис і характеристики
   - `brand` *[string]*: Бренд виробника
   - `condition` *[string]*: Стан (`NEW`, `USED`)
   - `price` *[number]*: Актуальна ціна продажу
   - `stockQuantity` *[number]*: Кількість на складі

4. **Order (Замовлення)**
   - `id` *[PK, string]*: Ідентифікатор
   - `userId` *[FK -> User.id, string]*: Покупець
   - `tradeInRequestId` *[FK -> TradeInRequest.id, string, optional]*: Застосована заявка Trade-In
   - `totalAmount` *[number]*: Сума позицій до вирахування кредиту
   - `tradeInCreditApplied` *[number]*: Зафіксований кредит Trade-In на момент оформлення
   - `amountDue` *[number]*: Сума до сплати (`totalAmount - tradeInCreditApplied`, не менше 0)
   - `status` *[string]*: `PENDING`, `CONFIRMED`, `DELIVERED`, `CANCELLED`
   - `createdAt` *[date]*: Дата оформлення

5. **OrderItem (Позиція замовлення)**
   - `id` *[PK, string]*: Ідентифікатор
   - `orderId` *[FK -> Order.id, string]*: Замовлення
   - `componentId` *[FK -> Component.id, string]*: Комплектуюча
   - `quantity` *[number]*: Кількість одиниць
   - `unitPrice` *[number]*: Ціна одиниці, зафіксована на момент оформлення

6. **TradeInRequest (Заявка Trade-In)**
   - `id` *[PK, string]*: Ідентифікатор
   - `userId` *[FK -> User.id, string]*: Власник заявки
   - `orderId` *[FK -> Order.id, string, optional]*: Замовлення, до якого застосовано кредит
   - `model` *[string]*: Модель комплектуючої
   - `serialNumber` *[string]*: Серійний номер
   - `condition` *[string]*: Заявлений стан
   - `photoUrls` *[string]*: Посилання на фото
   - `approvedCredit` *[number, optional]*: Схвалений менеджером кредит
   - `status` *[string]*: `INSPECTING`, `APPROVED`, `APPLIED`, `REJECTED`
   - `createdAt` *[date]*: Дата подання

## 3. Зв’язки

- `Category` 1 to N `Component`: у категорії багато комплектуючих; кожна комплектуюча належить одній категорії.
- `User` 1 to N `Order`: один користувач може зробити багато замовлень.
- `User` 1 to N `TradeInRequest`: один користувач може подати багато заявок Trade-In.
- `Order` 1 to N `OrderItem`: одне замовлення містить багато позицій.
- `Component` 1 to N `OrderItem`: одна комплектуюча може фігурувати в багатьох позиціях.
- `TradeInRequest` 0..1 to 0..1 `Order`: схвалена заявка може бути застосована не більше ніж до одного замовлення.

## 4. Критерії прийняття

- Комплектуючі пов’язуються із замовленням через окрему сутність `OrderItem`, без прямого many-to-many.
- Ціна фіксується в `OrderItem.unitPrice`, кредит — у `Order.tradeInCreditApplied`; подальші зміни каталогу чи оцінки Trade-In не змінюють уже оформлені замовлення.
- Заявка Trade-In застосовується до замовлення лише зі статусом `APPROVED` і після застосування отримує статус `APPLIED`.
- Усі зовнішні ключі (`FK`) підтримують цілісність і не допускають осиротілих записів.
