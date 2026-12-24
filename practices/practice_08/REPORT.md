# Отчёт по практике 8: Telegram Mini App для 3x-ui VPN бота

## Быстрые ссылки для проверки (репозиторий бота + UI + тесты)

- **Репозиторий проекта (`3x-ui-telegram-bot`):** https://github.com/Zhenka07/3x-ui-telegram-bot
- **Коммит с Mini App и тестами:** https://github.com/Zhenka07/3x-ui-telegram-bot/compare/e9370a2...91bb72c
- **Интерактивный прототип (все 6 состояний):** [`prototype.html`](./prototype.html)
- **Исходники фронтенда Mini App (`React + TypeScript + Vite + Tailwind`):** https://github.com/Zhenka07/3x-ui-telegram-bot/tree/main/webapp
- **UI-библиотека компонентов (`Button`, `Card`, `Input`, `Label`, `Badge`, `Dialog`, `Select`, `Alert`):** https://github.com/Zhenka07/3x-ui-telegram-bot/tree/main/webapp/src/components/ui
- **Единая тема и дизайн-токены (`CSS variables`):** https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/webapp/src/index.css
- **Форма выдачи ключа, валидация и защита от double-submit (`IssueVpnDialog.tsx`):** https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/webapp/src/components/IssueVpnDialog.tsx
- **Клиентские UI-тесты и E2E-тест (`Vitest + React Testing Library`, 7 тестов):** https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/webapp/src/__tests__/MiniApp.test.tsx
- **Go HTTP API, живой `XUIStore`, Telegram auth и embed фронтенда:**
  - HTTP API и SPA: https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/internal/webapp/server.go
  - Живой стор `3x-ui`: https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/internal/webapp/xui_store.go
  - Проверка `X-Telegram-Init-Data` (HMAC-SHA256): https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/internal/webapp/auth.go
  - Go-тесты API, авторизации и `XUIStore`: https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/internal/webapp/server_test.go
  - Локальный mock-сервер `3x-ui` с тестовыми данными и тестом: https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/internal/mockxui/server.go
- **Инструкция запуска и продакшн-деплоя:** https://github.com/Zhenka07/3x-ui-telegram-bot/blob/main/webapp/README.md

## 1. Пользовательский сценарий

Фронтенд представляет собой **Telegram Mini App** для управления VPN-доступом поверх проекта [`3x-ui-telegram-bot`](https://github.com/Zhenka07/3x-ui-telegram-bot) (реализация на Go с VLESS-Reality, QR-кодами и управлением клиентами из практик 4–5).

Основной сценарий пользователя:
1. Открыть Mini App — увидеть статус сервера Xray (`CPU`, `RAM`, версия, `Online`) и текущий список VPN-клиентов.
2. При необходимости отфильтровать клиентов по email или inbound.
3. Нажать **«+ Выдать VPN ключ»**, выбрать inbound, ввести имя клиента (`^[a-zA-Z0-9_-]{3,32}$`), выбрать пресет трафика (`30 / 50 / 100 / Безлимит`) и срока действия (`30 / 90 / 180 / Бессрочно`).
4. Отправить форму — новый клиент появляется в списке, и сразу открывается диалог с **QR-кодом (SVG)** и **VLESS Reality ссылкой** с кнопкой копирования.
5. Управлять клиентами прямо из карточек: показать ключ/QR, включить/поставить на паузу, сбросить счётчик трафика, удалить через диалог подтверждения.

## 2. Прототип и ручные доработки

- Интерактивный прототип: [`prototype.html`](./prototype.html) (открывается в браузере без сборки, переключает 6 состояний: начальный экран, форма ввода, `loading`, результат с QR + `vless://`, `empty`, `error` + Retry).
- **Что предложил AI в прототипе:** одноколоночный мобильный макет для Telegram Mini App (360–448 px), карточка статуса Xray и модальный сценарий выпуска ключа.
- **Что доработано вручную при переносе в React-код:**
  1. Согласована валидация email (`^[a-zA-Z0-9_-]{3,32}$`) и пресеты лимитов с логикой Go-бота (`internal/bot/handlers_wizard.go`).
  2. Добавлена синхронная защита от повторной отправки формы (`useRef` in-flight lock + состояние `disabled` у полей и кнопки).
  3. Подключена реальная генерация VLESS URI через `internal/vless/builder.go` в новом HTTP API (`internal/webapp/server.go`, `cmd/webapp/main.go`) и реальный рендер QR-кода (`qrcode`).
  4. Добавлены ARIA-атрибуты, привязка `<label htmlFor>`, закрытие модальных окон по `Escape`, видимый `:focus-visible`.

## 3. Стек, библиотека компонентов и тема

- **Стек:** React 18, TypeScript, Vite, Tailwind CSS (`3x-ui-telegram-bot/webapp/`).
- **UI-компоненты (`src/components/ui/`):** переиспользуемые примитивы в стиле `shadcn/ui`:
  - `Button`, `Card` (`CardHeader`, `CardTitle`, `CardContent`), `Input`, `Label`, `Badge`, `Dialog`, `Select`, `Alert`.
- **Единая тема (`src/index.css` + `tailwind.config.js`):** CSS-переменные (`--background`, `--card`, `--primary`, `--secondary`, `--destructive`, `--border`, `--ring`, `--radius`), адаптированные под тёмную тему Telegram Mini App и мобильный экран шириной от `360px`.

## 4. Реализованная логика и доступность

- **Go API и продакшн-встраивание (`3x-ui-telegram-bot`):**
  - Фронтенд встраивается внутрь единого бинарника `./admin-bot` через `//go:embed all:dist` (`webapp/embed.go`).
  - Реализованы маршруты `GET /api/v1/health`, `GET /api/v1/status`, `GET /api/v1/inbounds`, `GET /api/v1/clients`, `POST /api/v1/clients`, `PATCH /api/v1/clients/{inboundId}/{email}/toggle`, `POST /api/v1/clients/{inboundId}/{email}/reset`, `DELETE /api/v1/clients/{inboundId}/{email}`.
  - Подключены: живой `XUIStore` (`internal/webapp/xui_store.go`), авторизация Telegram `X-Telegram-Init-Data` по HMAC-SHA256 и `ADMIN_IDS` (`internal/webapp/auth.go`), кнопка `📱 Открыть Mini App` в меню бота и локальный стенд `cmd/mockxui` с фейковыми данными (`internal/mockxui/server.go`).
- **Доступность:**
  - Явные `<label htmlFor>` у каждого поля и фильтра;
  - Понятные сообщения об ошибках через `role="alert"` и `aria-invalid`;
  - Навигация клавиатурой (`Tab`, `Enter`, `Escape` для диалогов) и видимый `focus-visible`;
  - Верстка без горизонтального скролла на узком мобильном экране (`max-w-md` + адаптивные сетки).

## 5. Клиентские и интеграционные тесты

Тесты находятся в `3x-ui-telegram-bot/webapp/src/__tests__/MiniApp.test.tsx` (Vitest + React Testing Library + `@testing-library/user-event`), `3x-ui-telegram-bot/internal/webapp/server_test.go` и `3x-ui-telegram-bot/internal/mockxui/server_test.go`:

- **Auth header:** проверка автоматической передачи `X-Telegram-Init-Data` в API-запросах.
- **Loading / Empty / Error + Retry:** проверка скелетонов загрузки, пустого экрана, ошибки API (`502`) и повторного запроса по кнопке.
- **Валидация формы:** проверка пустого email, запрещённых символов (`bad@user!`), отрицательного лимита трафика и закрытия диалога по `Escape` — `POST /api/v1/clients` не вызывается.
- **Защита от double-submit:** двойной клик + повторный `Enter` при активном запросе вызывают ровно **1** `POST /api/v1/clients`, кнопка переходит в состояние `disabled` («Выпуск...»).
- **E2E сценарий на клиенте:** выбор inbound -> ввод `max_laptop` -> выбор `100 ГБ` и `90 дн.` -> отправка -> появление диалога с `vless://...#max_laptop` -> появление клиента в списке -> удаление через диалог подтверждения.
- **Go интеграция:** проверка `WithTelegramAuth` (HMAC `401`/`403`/`200`), `XUIStore` и `mockxui` против `xui.APIClient`.

### Зафиксированные результаты прогонов

1. **Фронтенд тесты (`cd webapp && npm test`):** `Test Files 1 passed (1)`, `Tests 7 passed (7)` за `4.32s`.
2. **Сборка TypeScript и Vite (`npm run build`):** успешная сборка (`dist/index.html`, CSS и JS бандлы) за `4.53s`.
3. **Go тесты (`go test -count=1 -v ./internal/... ./cmd/...`):** все пакеты (`config`, `mockxui`, `sshtunnel`, `storage`, `updater`, `vless`, `webapp`, `xui`) прошли без ошибок.
4. **Сборка единого бинарника и живой стенд:** собран `./admin-bot` (`13M`, `CGO_ENABLED=0`), а также запущена связка `cmd/mockxui` (`:2053`) + `cmd/webapp` (`:8080`) через `XUIStore`.
