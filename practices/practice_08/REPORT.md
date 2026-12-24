# Отчёт по практике 8: Telegram Mini App для 3x-ui VPN бота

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

- **Go API (`internal/webapp/server.go`, `cmd/webapp/main.go`):**
  - `GET /api/v1/health`, `GET /api/v1/status`, `GET /api/v1/inbounds`, `GET /api/v1/clients`, `POST /api/v1/clients`, `PATCH /api/v1/clients/{inboundId}/{email}/toggle`, `POST /api/v1/clients/{inboundId}/{email}/reset`, `DELETE /api/v1/clients/{inboundId}/{email}`.
- **Доступность:**
  - Явные `<label htmlFor>` у каждого поля и фильтра;
  - Понятные сообщения об ошибках через `role="alert"` и `aria-invalid`;
  - Навигация клавиатурой (`Tab`, `Enter`, `Escape` для диалогов) и видимый `focus-visible`;
  - Верстка без горизонтального скролла на узком мобильном экране (`max-w-md` + адаптивные сетки).

## 5. Клиентские и интеграционные тесты

Тесты находятся в `3x-ui-telegram-bot/webapp/src/__tests__/MiniApp.test.tsx` (Vitest + React Testing Library + `@testing-library/user-event`) и `3x-ui-telegram-bot/internal/webapp/server_test.go` (Go HTTP API):

- **Loading / Empty / Error + Retry:** проверка скелетонов загрузки, пустого экрана, ошибки API (`502`) и повторного запроса по кнопке.
- **Валидация формы:** проверка пустого email, запрещённых символов (`bad@user!`), отрицательного лимита трафика и закрытия диалога по `Escape` — `POST /api/v1/clients` не вызывается.
- **Защита от double-submit:** двойной клик + повторный `Enter` при активном запросе вызывают ровно **1** `POST /api/v1/clients`, кнопка переходит в состояние `disabled` («Выпуск...»).
- **E2E сценарий на клиенте:** выбор inbound -> ввод `max_laptop` -> выбор `100 ГБ` и `90 дн.` -> отправка -> появление диалога с `vless://...#max_laptop` -> появление клиента в списке -> удаление через диалог подтверждения.

### Зафиксированные результаты прогонов

1. **Фронтенд тесты (`cd webapp && npm test`):** `Test Files 1 passed (1)`, `Tests 6 passed (6)` за `4.39s`.
2. **Сборка TypeScript и Vite (`npm run build`):** успешная сборка (`dist/index.html`, `dist/assets/index-Bka4PJ-V.css`, `dist/assets/index-s-IEbmYc.js`) за `4.48s`.
3. **Go тесты (`/usr/local/go/bin/go test -v ./internal/... ./cmd/webapp/...`):** все пакеты (`config`, `sshtunnel`, `storage`, `updater`, `vless`, `webapp`, `xui`) прошли без ошибок (`TestCreateToggleResetDeleteFlow` PASS).
4. **Live smoke-check (`WEBAPP_DIST=webapp/dist PORT=8089 /usr/local/go/bin/go run ./cmd/webapp`):** проверены ответы `GET /api/v1/health` (`200 OK`), `GET /` (`200 OK`), `GET /api/v1/clients` и создание клиента `smoke_client` через `POST /api/v1/clients` с выдачей реального `vless://` URI.
