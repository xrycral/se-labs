# Spec

## Намір
Зібрати архітектуру магазину в компонентну діаграму на PlantUML. Вона має сідати на те, що вже є: модель з першого завдання, вимоги з другого, sequence з третього і процес з четвертого. Нових підсистем «бо в магазині так прийнято» не додаю.

## Модулі
- Web UI — те, що бачить клієнт і менеджер у браузері. Йому потрібні IOrderApi і ICatalogApi.
- REST API — єдині двері для UI. Віддає IOrderApi (submitOrder, addAddress, confirmOrder, getOrderHistory, updateOrderStatus) і ICatalogApi (listProducts, filterByCategory). Сам ходить у IOrderService, ICatalogService і IOAuth.
- OrderService — оформлення і опрацювання замовлень. Віддає IOrderService. Йому потрібні IOrderRepository, IAddressRepository, ICatalogRepository.
- CatalogService — каталог. Віддає ICatalogService, читає через ICatalogRepository.
- Data Access — доступ до таблиць з ER. Віддає IOrderRepository (createOrder, createItem, findByCustomer, updateStatus), IAddressRepository (findAddress, findAddresses, createAddress), ICatalogRepository (getPrice, findProducts, findByCategory). Під ним ISql.
- Relational DB — самі таблиці: Customer, Address, Order, OrderItem, Product, Category. Віддає ISql.

## Межа системи і зовнішні інтеграції
Всередині межі ці шість модулів. Ззовні тільки Identity Provider (OAuth 2.0 / OIDC): він віддає IOAuth (validateToken). Він потрібен, бо в сценаріях клієнт уже в системі, а NFR-3 закриває сесію через 30 хвилин бездіяльності. Платіжний шлюз, доставку і пошту не малюю. У другому завданні вони в «Поза обсягом», сутності Payment у моделі немає.

## Критерії прийняття
1. Є компоненти кожного шару: UI, API, сервіси, Data Access, БД.
2. Компоненти чіпляються один до одного тільки через інтерфейс: хтось надає, хтось вимагає. Прямих стрілок «просто так» немає.
3. Межа системи видна. Те, що зовні, лежить зовні.
4. Кожен компонент і кожна залежність до чогось трасуються: модель, вимога, взаємодія або процес. Це в traceability.md.
5. Того, чого не було раніше (Payment, Email), тут теж немає.
6. Назви інтерфейсів і операцій ті самі, що на sequence і в процесі: submitOrder, addAddress, confirmOrder і решта.
7. Картинка збігається з .puml.
