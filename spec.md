# Spec

## Намір
Зробити ER-модель онлайн-магазину в 3NF: які сутності є, які в них атрибути і як вони між собою зв’язані.

## Сутності та атрибути
- Customer(id, name, email) - клієнт
- Address(id, customer_id, line, city) — адреса клієнта
- Order(id, customer_id, address_id, created_at, status) — замовлення
- Product(id, name, price) — товар та поточна ціна в каталозі
- Category(id, name) — категорія
- OrderItem(order_id, product_id, quantity, unit_price) — рядок замовлення.
  unit_price — ціна на момент покупки

## Зв'язки
- Customer 1 — 0..N Address
- Customer 1 — 0..N Order
- Address 1 — 0..N Order
- Order 1 — 1..N OrderItem
- Product 1 — 0..N OrderItem
- Product N — M Category

## Критерії прийняття
1. Асоціативна сутність з’являється тільки там, де в самого зв’язку є свої атрибути. Наприклад, кількість і ціна на момент покупки живуть у рядку замовлення, а не «просто між» замовленням і товаром.
2. Модель у 3NF: кожне поле залежить тільки від ключа своєї сутності. Немає атрибутів, які насправді належать іншій сутності або залежать від частини ключа.
