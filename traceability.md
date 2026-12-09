# Трасування архітектури до попередніх моделей

## Компоненти

| Компонент | Дані (Завдання 1) | Вимоги (Завдання 2) | Взаємодія (Завдання 3) | Процес (Завдання 4) |
|---|---|---|---|---|
| Web UI | відображає Address, Order, Product | UC «Переглянути каталог товарів», «Оформити замовлення», «Переглянути історію замовлень», «Опрацювати замовлення»; NFR-2, NFR-4 | актор Клієнт | відправляє submitOrder, addAddress, confirmOrder; приймає requireAddress, priceChanged, error, orderNumber і total |
| REST API | — | NFR-1, NFR-3 | передає submitOrder від клієнта до OrderService | передає повідомлення між доріжками Клієнт і OrderService |
| OrderService | Order, OrderItem, Address | FR-1…FR-8 | учасник OrderService у S1–S4 | усі кроки доріжки OrderService |
| CatalogService | Product, Category | UC «Переглянути каталог товарів», «Відфільтрувати товари за категорією» | — (каталог не розписано сценаріями) | — |
| Data Access | Address, Order, OrderItem, Product, Category (усі сутності) | NFR-6 (UUID, UTC) | учасники Address, Product, Order, OrderItem | кроки «Створити Order / OrderItem / Address», «Отримати поточні ціни» |
| Relational DB | усі таблиці ER-моделі | NFR-5 (доступність 99,5%) | — | — |
| Identity Provider (поза межею) | ідентифікатор клієнта (UUID) для Customer | передумова «клієнт увійшов у систему», NFR-3 | — | — |

## Залежності

| Залежність | Джерело в попередніх завданнях |
|---|---|
| Web UI → IOrderApi | submitOrder, addAddress, confirmOrder (Завдання 3 і 4); UC «Опрацювати замовлення» — updateOrderStatus |
| Web UI → ICatalogApi | UC «Переглянути каталог товарів», «Відфільтрувати товари за категорією» (Завдання 2) |
| REST API → IOrderService | submitOrder, addAddress, confirmOrder (Завдання 3) |
| REST API → ICatalogService | UC каталогу (Завдання 2) |
| REST API → IOAuth | передумова «клієнт увійшов», NFR-3 (Завдання 2) |
| OrderService → IOrderRepository | createOrder, createItem (Завдання 3) |
| OrderService → IAddressRepository | findAddress, findAddresses, createAddress (Завдання 3) |
| OrderService → ICatalogRepository | getPrice (Завдання 3), «Отримати поточні ціни товарів» (Завдання 4) |
| CatalogService → ICatalogRepository | Product і Category (Завдання 1) |
| Data Access → ISql | усі сутності ER-моделі (Завдання 1) |

Customer зберігається в БД, ідентифікатор береться з токена Identity Provider; реєстрація клієнтів у «Поза обсягом» (Завдання 2).
