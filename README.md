# Crypto Slots · Telegram Mini App

Игровое приложение с балансом, историей раундов, ежедневным бонусом, заданиями и таблицей лидеров. Веб-интерфейс работает в браузере или внутри Telegram. Бот открывает Mini App, а Express API обрабатывает игровые действия и хранит данные в SQLite.

## Локальный запуск без Telegram

Понадобятся Node.js с npm и поддержка нативного модуля `better-sqlite3`. Все команды выполняются из корня проекта. Для новой копии в PowerShell

```powershell
git clone https://github.com/xelsing1991-maker/crypto-slots-telegram-mini-app.git
cd crypto-slots-telegram-mini-app
npm install
Copy-Item .env.example .env
```

В [.env](.env.example) замените `ADMIN_TOKEN` собственным значением. Для локального просмотра оставьте `DEMO_AUTH=true`. Этот режим разрешает вход без данных Telegram. Скрипт `dev:web` слушает на всех сетевых интерфейсах, поэтому не открывайте деморежим для внешнего доступа.

В первом терминале запустите API. При старте [server.ts](apps/api/src/server.ts) вызывает миграции. Для отдельного запуска миграций предусмотрена команда `npm run db:migrate`.

```powershell
npm run dev:api
```

Во втором терминале откройте ту же папку и запустите веб-приложение.

```powershell
npm run dev:web
```

Откройте [localhost:5173](http://localhost:5173). В режиме разработки [Vite](vite.config.ts) перенаправляет `/api` на `http://localhost:3000`. При смене `PORT` обновите и адрес прокси.

## Компоненты и настройки

| Компонент | Технологии и параметры |
| --- | --- |
| [Веб-интерфейс](apps/web) | React 19, Vite 6, TypeScript, Tailwind CSS, Framer Motion |
| [API](apps/api/src/server.ts) | Express 4, Zod, `PORT`, `CORS_ORIGIN` |
| [Хранилище](apps/api/src/db/migrate.ts) | SQLite через `better-sqlite3`. В примере `DATABASE_PATH=./data/crypto-slots.sqlite` |
| [Бот](apps/bot/src/bot.ts) | Telegraf, `BOT_USERNAME`, `PUBLIC_WEBAPP_URL` |
| [Настройки игры](slot_config.json) | Конфигурация слота. Стартовый баланс и диапазон ежедневного бонуса заданы в `.env` |

## Подключение Telegram

1. Установите `DEMO_AUTH=false`. Укажите один токен в `BOT_TOKEN` и `TELEGRAM_BOT_TOKEN`. Бот первым читает `BOT_TOKEN`, API первым читает `TELEGRAM_BOT_TOKEN`.
2. Задайте `BOT_USERNAME` и адрес приложения с HTTPS в `PUBLIC_WEBAPP_URL`. Укажите разрешённый источник в `CORS_ORIGIN`. Храните `.env` локально.
3. Запустите `npm run dev:bot` рядом с уже запущенными веб-приложением и API. Для одновременного запуска всех трёх процессов есть `npm run dev`.
4. Откройте бота и отправьте `/start`. Кнопка «Играть» откроет Mini App.

Пользовательские маршруты принимают `x-telegram-init-data`. Для запросов к `/api/admin/*` нужен отдельный заголовок `x-admin-token`. В [обработчике доступа](apps/api/src/middleware/auth.ts) показано, как выбирается режим авторизации.

## Симуляция и сборка

[Симулятор](scripts/simulate.ts) читает конфигурацию слота. Команда `npm run simulate -- --spins 1000 --bet 10` задаёт число раундов и размер ставки. Результат выводится в консоль и сохраняется в `reports/rtp-<число раундов>-<время>.json`. Расчёт по выборке зависит от конкретного прогона.

`npm run build` собирает веб-интерфейс, API и бота. В [docker-compose.yml](docker-compose.yml) nginx читает готовый каталог `dist/web` с компьютера и слушает порт 8080. API использует порт 3000. Для совместной работы по одному адресу настройте проксирование `/api` отдельно, поскольку прокси Vite действует только при разработке.

## Лицензия

MIT License
