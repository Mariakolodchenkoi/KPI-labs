# Специфікація архітектури: Онлайн-магазин одягу (UC5)

## 1. Межі системи
Система забезпечує роботу онлайн-магазину одягу з фокусом на оформлення та оплату замовлень (`UC5`), роботу з каталогом і кошиком та обробку оплат

- **У межах системи (`In-Scope`):** клієнтський інтерфейс (`UI`), контролер оформлення (`CheckoutController`), сервіси бізнес-логіки (`OrderService`, `ProductService`, `PaymentService`), сервіс сповіщень (`NotificationService`), доступ до даних (`Data Access Layer (DAL)`) та база даних (`Database (PostgreSQL)`)
- **Поза межами системи (`External / Out-of-Scope`):** користувачі (`Guest`, `Authenticated user` / `Customer`, `Admin`) та зовнішній платіжний сервіс (`External Payment service`)

## 2. Внутрішні компоненти (Модулі)
1. **UI:** відображення каталогу та залишків (`Product.stock_quantity`), робота з кошиком, зміна `quantity`, введення адреси доставки (з перевіркою обов'язкових полів) і платіжних даних, запуск і повтор оплати, показ статусів (`PAID` / `PENDING_PAYMENT`)
2. **CheckoutController:** прийом запитів на оформлення та оплату замовлення, базова перевірка даних і передача виклику в `OrderService`
3. **OrderService:** ведення замовлень (`Order`: `id`, `customerId`, `totalAmount`, `status`, `createdAt`) і позицій (`OrderItem`: `id`, `orderId`, `productId`, `quantity`, `unitPrice`), оновлення `quantity` без дублікатів, перерахунок `Order.totalAmount`, паралельна підготовка (`fork/join`) та оплата, виставлення статусу `PAID` або `PENDING_PAYMENT` (зі збереженням кошика при `DECLINED`, таймауті чи відсутності відповіді) і повторна спроба оплати
4. **ProductService:** перевірка наявності, актуальних даних, ціни та залишків товарів (`Product`: `id`, `categoryId`, `title`, `description`, `price`, `stock_quantity`) і резервування позицій під час оформлення
5. **PaymentService:** формування запиту на оплату з `Order.totalAmount`, обмін із зовнішнім платіжним сервісом, фіксація спроби в `Payment` (`id`, `orderId`, `amount`, `status`, `createdAt`) та передача результату (`SUCCESS`, `DECLINED` або відсутність відповіді / таймаут)
6. **NotificationService:** підготовка та надсилання покупцю сповіщень про статус замовлення та результат оплати
7. **Data Access Layer (DAL):** шар репозиторіїв і транзакцій поверх БД для сутностей `Order`, `OrderItem`, `Product`, `Payment` і кошика
8. **Database (PostgreSQL):** зберігання реляційних таблиць (`orders`, `order_items`, `products`, `payments`, `carts`, `users`) та підтримка зв'язків і цілісності даних

## 3. Зовнішні інтеграції
- **External Payment service:** зовнішній платіжний сервіс (`HTTPS / TLS 1.3`, `PCI DSS`), який проводить авторизацію/списання коштів і повертає `SUCCESS`, `DECLINED` або не відповідає при збої/таймауті

## 4. Інтерфейси
- **UI**
  - Provides: немає (клієнтський інтерфейс)
  - Requires: `ICheckoutAPI`
- **CheckoutController**
  - Provides: `ICheckoutAPI`
  - Requires: `IOrderManagement`
- **OrderService**
  - Provides: `IOrderManagement`
  - Requires: `IProductReservation`, `IPaymentProcessing`, `INotificationClient`, `IDataAccess`
- **ProductService**
  - Provides: `IProductReservation`
  - Requires: `IDataAccess`
- **PaymentService**
  - Provides: `IPaymentProcessing`
  - Requires: `IPaymentServiceAPI`, `IDataAccess`
- **NotificationService**
  - Provides: `INotificationClient`
  - Requires: `IDataAccess`
- **Data Access Layer (DAL)**
  - Provides: `IDataAccess`
  - Requires: `ISQLDatabase`
- **Database (PostgreSQL)**
  - Provides: `ISQLDatabase`
  - Requires: немає
