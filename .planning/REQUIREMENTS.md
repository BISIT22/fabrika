# Requirements: SMM Контент-Фабрика (AI)

**Defined:** 2026-07-27
**Core Value:** Конвейер «задал тему → получил готовый контент-план → включил автопостинг» — пользователь платит за экономию времени и автоматизацию, а не за доступ к модели.

## v1 Requirements

Скоуп MVP (тонкий сквозной срез, PROJECT.md §10 DoD). Каждое требование маппится на фазу роадмапа.

### Foundation & Compliance (FND)

- [ ] **FND-01**: Проект-скелет Next.js (App Router) + TypeScript + Tailwind запускается локально, страницы-заглушки открываются
- [ ] **FND-02**: Подключены Supabase-клиенты — браузерный (anon) и серверный (service role) через `@supabase/ssr`
- [ ] **FND-03**: Принято и зафиксировано решение по хостингу с учётом 152-ФЗ (Supabase Cloud только dev/test; для прод-PII — self-hosted на РФ-VPS или РФ-Postgres)
- [ ] **FND-04**: Модуль шифрования `lib/crypto.ts` (AES-256-GCM на встроенном `crypto`, ключ из `ENCRYPTION_KEY`), общий для приложения и воркера
- [ ] **FND-05**: `.env.example` содержит все переменные окружения (Supabase, провайдеры, ЮKassa, ENCRYPTION_KEY, APP_URL)

### Authentication (AUTH)

- [ ] **AUTH-01**: Пользователь может зарегистрироваться (email+пароль либо magic link) через Supabase Auth
- [ ] **AUTH-02**: Пользователь может войти и выйти; сессия сохраняется между обновлениями страницы
- [ ] **AUTH-03**: После регистрации автоматически создаётся строка в `profiles` с планом free и стартовыми кредитами (10 текст / 5 картинок)
- [ ] **AUTH-04**: Страницы дашборда защищены — неавторизованного редиректит на /login

### Data Model & Security (SEC)

- [ ] **SEC-01**: Созданы миграции всех таблиц (profiles, brand_profiles, posts, channels, scheduled_posts, usage_logs, subscriptions)
- [ ] **SEC-02**: RLS включён на всех таблицах; политики через `(select auth.uid())`; пользователь видит только свои строки
- [ ] **SEC-03**: `channels.credentials` шифруются перед записью (через `lib/crypto.ts`), не хранятся в открытом виде
- [ ] **SEC-04**: service-role-ключ используется только на сервере/в воркере, никогда не уходит на клиент

### Provider Abstraction (PROV)

- [ ] **PROV-01**: Интерфейс `TextProvider` с методом `generatePosts(brief): Promise<string[]>`; выбор провайдера через `TEXT_PROVIDER`
- [ ] **PROV-02**: Интерфейс `ImageProvider` с методом `generateImage(prompt): Promise<Buffer>`; выбор через `IMAGE_PROVIDER`
- [ ] **PROV-03**: Ленивый env-ключевой реестр-фабрика адаптеров; никаких прямых вызовов конкретного API из бизнес-логики
- [ ] **PROV-04**: Минимум два реальных текст-адаптера (YandexGPT + GigaChat), не заглушки; адаптер возвращает `costRub`
- [ ] **PROV-05**: Минимум два реальных image-адаптера (YandexART + Kandinsky/FusionBrain), async-aware (скрывают poll-for-result)

### Brand Profiles (BRAND)

- [ ] **BRAND-01**: CRUD бренд-профиля: название, ниша, продукт/услуга, tone of voice, целевая аудитория, стоп-слова
- [ ] **BRAND-02**: tone of voice, аудитория и стоп-слова реально попадают в промпт генерации (бренд-профиль → генерация)
- [ ] **BRAND-03**: Пользователь видит список своих бренд-профилей и может выбрать активный для генерации

### Text Generation (TEXT)

- [ ] **TEXT-01**: По выбранному бренд-профилю + теме генерируются несколько вариантов (3) текста на выбор
- [ ] **TEXT-02**: Генерация списывает текст-кредит атомарно (Postgres RPC `consume_credit`) ПОСЛЕ успешного платного вызова
- [ ] **TEXT-03**: Каждая генерация логируется в `usage_logs` (kind, provider, cost_rub)
- [ ] **TEXT-04**: При нуле кредитов генерация блокируется с подсказкой про апгрейд тарифа

### Image Generation (IMG)

- [ ] **IMG-01**: К посту генерируется одно изображение по промпту (переиспользует реестр/RPC из TEXT)
- [ ] **IMG-02**: Картинка сохраняется в Supabase Storage, ссылка пишется в `posts.image_url`
- [ ] **IMG-03**: Генерация картинки списывает image-кредит атомарно и логируется в `usage_logs`

### Content Calendar (CAL)

- [ ] **CAL-01**: Страница /calendar — месячный календарь, посты отображаются на датах
- [ ] **CAL-02**: Можно создать пост (текст+картинка) и задать дату/время публикации
- [ ] **CAL-03**: При планировании создаётся запись в `scheduled_posts` (status pending), пост получает статус scheduled
- [ ] **CAL-04**: Статус поста виден в UI (draft/scheduled/published/failed) — бейдж/цвет

### Channels (CHAN)

- [ ] **CHAN-01**: Подключение Telegram: токен бота + @username канала; проверка на connect-time, что бот — админ канала (`getChatMember`)
- [ ] **CHAN-02**: Подключение VK: USER-токен админа сообщества (scope `wall`,`photos`,`groups`); проверка доступа тестовым вызовом на connect-time
- [ ] **CHAN-03**: Токены шифруются перед сохранением в `channels.credentials`; VK изолирован за адаптером

### Auto-Posting (POST)

- [ ] **POST-01**: Воркер `worker/scheduler.ts` раз в минуту берёт `scheduled_posts` с `publish_at <= now()` и статусом pending
- [ ] **POST-02**: Захват задач атомарный (`UPDATE ... FROM (SELECT ... FOR UPDATE SKIP LOCKED) ... RETURNING`) — без двойной публикации
- [ ] **POST-03**: Публикация в Telegram (`sendPhoto`/`sendMessage`) и VK (`wall.post`); при успехе — published, при ошибке — failed + текст ошибки
- [ ] **POST-04**: `publish_at` хранится в UTC; планирование корректно для разных часовых поясов (11 поясов РФ); retry-once-then-fail
- [ ] **POST-05**: Запланированный пост реально публикуется в тестовый TG-канал в назначенное время (DoD §10.6)

### Billing & Subscriptions (BILL)

- [ ] **BILL-01**: Страница /billing с тарифами (Free/Start 990/Pro 2490/Agency 5900) и лимитами
- [ ] **BILL-02**: Создание платежа ЮKassa (прямая REST-интеграция, официального Node-SDK нет)
- [ ] **BILL-03**: Рекуррент — сохранение способа оплаты (`save_payment_method` + `merchant_customer_id`), последующие авто-списания по `payment_method_id`
- [ ] **BILL-04**: Вебхук подтверждения на Route Handler (`app/api/webhooks/yookassa`, не Server Action); идемпотентность; верификация источника + re-fetch платежа из ЮKassa
- [ ] **BILL-05**: При успешной оплате обновляются `subscriptions` и `profiles.plan`, пересчитываются лимиты кредитов; обработаны отмена и продление периода
- [ ] **BILL-06**: НПД-чек (самозанятость) сформирован и проверен на реальной тестовой транзакции

## v2 Requirements

Отложено (PROJECT.md «v1» Sprint 7+ и «v2»). Отслеживается, но не в текущем роадмапе MVP.

### Пакетная генерация и шаблоны (BATCH)
- **BATCH-01**: Генерация контент-плана на N дней по M темам с раскладкой по датам
- **BATCH-02**: Библиотека шаблонов постов по нишам

### Редактор и аналитика (V1X)
- **V1X-01**: Базовый редактор картинок (текст поверх, логотип, пресеты стиля)
- **V1X-02**: Простая аналитика (сколько опубликовано/запланировано, разбивка по каналам)

### Расширение (V2)
- **V2-01**: Командные роли / клиентские суб-аккаунты для агентств
- **V2-02**: Каналы Дзен / Одноклассники
- **V2-03**: Автоответы на комментарии
- **V2-04**: Маркировка рекламы (ОРД) — при появлении рекламных форматов

## Out of Scope

Явно исключено из MVP. Зафиксировано, чтобы не тащить обратно.

| Feature | Reason |
|---------|--------|
| Пакетная/массовая генерация | Множит cost-риск и UX-сложность до проверки единичного сквозного пути; сначала §10 DoD |
| Библиотека шаблонов по нишам | Требует контент-операций; конкурирует за фокус с качеством бренд-профиля (реальный дифференциатор) |
| Редактор картинок | Отдельная многонедельная фича (canvas/drag-drop/ассеты), ортогональна циклу generate→schedule→publish |
| Аналитика (любая, включая минимальную) | Требует read-side API TG/VK (stats), новая интеграционная поверхность без влияния на Core Value |
| Командные роли / суб-аккаунты | RLS/биллинг/владение профилями завязаны на single-user; multi-seat — переделка модели данных |
| Instagram/Meta | Ограничены в РФ — не включаем вовсе |
| Дзен / Одноклассники | Каждый канал — новый адаптер с churn-риском; дилюция надёжности TG+VK |
| ОРД (маркировка рекламы) | В MVP только органика — юр. триггер ОРД не наступает |
| Redis / BullMQ | Избыточно; очередь = таблица `scheduled_posts` + опрос воркером |

## Traceability

Маппинг каждого требования на ровно одну фазу роадмапа (финальная нумерация ROADMAP.md, Phases 1–7). Обновлено при создании ROADMAP.md.

| Requirement | Phase | Status |
|-------------|-------|--------|
| FND-01 | Phase 1 | Pending |
| FND-02 | Phase 1 | Pending |
| FND-03 | Phase 1 | Pending |
| FND-04 | Phase 1 | Pending |
| FND-05 | Phase 1 | Pending |
| SEC-01 | Phase 2 | Pending |
| SEC-02 | Phase 2 | Pending |
| SEC-04 | Phase 2 | Pending |
| AUTH-01 | Phase 2 | Pending |
| AUTH-02 | Phase 2 | Pending |
| AUTH-03 | Phase 2 | Pending |
| AUTH-04 | Phase 2 | Pending |
| PROV-01 | Phase 3 | Pending |
| PROV-02 | Phase 3 | Pending |
| PROV-03 | Phase 3 | Pending |
| PROV-04 | Phase 3 | Pending |
| BRAND-01 | Phase 3 | Pending |
| BRAND-02 | Phase 3 | Pending |
| BRAND-03 | Phase 3 | Pending |
| TEXT-01 | Phase 3 | Pending |
| TEXT-02 | Phase 3 | Pending |
| TEXT-03 | Phase 3 | Pending |
| TEXT-04 | Phase 3 | Pending |
| PROV-05 | Phase 4 | Pending |
| IMG-01 | Phase 4 | Pending |
| IMG-02 | Phase 4 | Pending |
| IMG-03 | Phase 4 | Pending |
| CAL-01 | Phase 5 | Pending |
| CAL-02 | Phase 5 | Pending |
| CAL-03 | Phase 5 | Pending |
| CAL-04 | Phase 5 | Pending |
| CHAN-01 | Phase 6 | Pending |
| CHAN-02 | Phase 6 | Pending |
| CHAN-03 | Phase 6 | Pending |
| SEC-03 | Phase 6 | Pending |
| POST-01 | Phase 6 | Pending |
| POST-02 | Phase 6 | Pending |
| POST-03 | Phase 6 | Pending |
| POST-04 | Phase 6 | Pending |
| POST-05 | Phase 6 | Pending |
| BILL-01 | Phase 7 | Pending |
| BILL-02 | Phase 7 | Pending |
| BILL-03 | Phase 7 | Pending |
| BILL-04 | Phase 7 | Pending |
| BILL-05 | Phase 7 | Pending |
| BILL-06 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 46 total (distinct IDs FND-01..BILL-06)
- Mapped to phases: 46
- Unmapped: 0 ✓
- Каждое требование ровно в одной фазе, дублей нет
- Примечание: ранняя редакция указывала «45 total» — это была арифметическая ошибка счёта; фактически 46 distinct REQ-ID
- Примечание: `lib/crypto.ts` (крипто-модуль) строится в Phase 1 (FND-04); фактическое шифрование `channels.credentials` (SEC-03) применяется и проверяется в Phase 6, где впервые сохраняются реальные токены
- v1.x/v2 (BATCH/V1X/V2) — вне MVP-роадмапа; заходит после первых платящих, отдельным майлстоуном

---
*Requirements defined: 2026-07-27*
*Last updated: 2026-07-27 after ROADMAP creation (traceability remapped to Phases 1–7)*
