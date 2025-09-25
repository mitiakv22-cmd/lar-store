# LAR Store (многостраничный)

Страницы: главная, каталог, товар, о бренде, контакты. Товары в JSON. Корзина в localStorage. Оформление — WhatsApp.

## Где менять
- `assets/js/products.json` — цены, названия, категории, фото, варианты.
- `assets/css/styles.css` — шрифты и цвета (через CSS‑переменные).
- `assets/js/app.js` — номер WhatsApp (const phone = '48700000000').

## Навигация
- Каталог загружает товары из JSON, фильтрует и сортирует.
- Страница товара открывается по ссылке `product.html?id=<id>`.

## Запуск локально
- Открой `index.html` или `python -m http.server 8000`.

## Деплой
- Vercel / Netlify / GitHub Pages — просто загрузить папку.
