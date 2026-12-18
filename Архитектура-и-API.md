## 1. Общая компонентная диаграмма

https://drive.google.com/file/d/1lCmgyK0IdYvg4zgg08HIBsXD0f9-L-Fk/view?usp=sharing

<img width="1728" height="500" alt="2ff61883-26b9-4468-b97f-e8b7e3d01eeb" src="https://github.com/user-attachments/assets/d053021a-8a88-493b-ac61-084cc4d3e14c" />

## 2. СХЕМА БД

<img width="2301" height="900" alt="0e6caf1d-3c89-4156-802a-8b8f1cb4a035" src="https://github.com/user-attachments/assets/34d54edf-aa06-4c70-a839-3b21eb0e7966" />

https://dbdiagram.io/d/6acb88b227cfb7f1bcd500ac

# 2.1 Основные таблицы

Схема реализована в `backend/db/models.py` (SQLAlchemy declarative). Ниже перечислены таблицы, фактически присутствующие в текущей версии.

**roles:** Справочник ролей пользователей (`id`, `name`, `description`). Значения `name`: `guest`, `user`, `premium`, `admin`. При регистрации назначается `user`.

**users:** Учётные записи (`id`, `email`, `password_hash`, `role_id`, `status`, `created_at`, `updated_at`). Статусы: `active`, `inactive`, `banned`.

**sources:** Источники данных для парсинга (`id`, `type`, `url`, `name`, `parse_frequency`, `status`, `last_parsed_at`, `legal_consent_flag`, `editorial_policy_url`, `geo_scope`, `source_quality_score`, `telegram_channel_id`, `access_method`). Тип источника фактически определяется диспетчером `get_parser_for_source` и может быть `web`, `rss`, `atom`, `xml`, `api`, `telegram`. Статусы: `active`, `paused`, `error`. `access_method` в стартовых данных — `scraper`.

**news:** Нормализованные новости (`id`, `source_id`, `category_id`, `region_id`, `title`, `content`, `snippet`, `image_url`, `original_url`, `original_url_key`, `content_hash`, `published_at`, `created_at`, `cluster_id`, `canonical_news_id`, `external_message_id`, `telegram_metadata`, `language_code`, `is_explicit`, `clickbait_score`, `views_count`, `content_status`, `quality_score`). `content_status`: `active`, `blocked`, `deleted`. Свойство модели `deleted` возвращает `True` при `content_status == "deleted"`.

**regions:** Справочник регионов (`id`, `name`, `code`, `description`).

**languages:** Справочник языков (`id`, `name`, `code`).

**categories:** Рубрики новостей (`id`, `name`, `slug`).

**tags:** Теги (`id`, `name`, `slug`, `is_system`). Признак `is_system` — системный (управляемый через админку) или пользовательский.

**news_tags:** Связь новостей с тегами many-to-many (`news_id`, `tag_id`). Используется в `News.tags` (`secondary=news_tags`).

**news_categories:** Связь many-to-many (`news_id`, `category_id`) определена в схеме, но в текущей версии не используется: у новости одна категория через `News.category_id` (FK), а не через M2M.

**bookmarks:** Закладки (`id`, `user_id`, `news_id`, `created_at`). Уникальная пара `(user_id, news_id)`.

**view_history:** История просмотров (`id`, `user_id`, `news_id`, `viewed_at`, `dwell_ms`, `viewport_position`). Поля `dwell_ms` и `viewport_position` в модели присутствуют, через API не задаются.

**user_consents:** Согласия (`id`, `user_id`, `terms_version`, `personal_data_consent`, `marketing_consent`, `accepted_at`, `ip_hash`). При регистрации создаётся запись с `terms_version="2026-01"`, `personal_data_consent=true`, `marketing_consent=false`.

**user_preferences:** Настройки интересов (`user_id`, `muted_sources`, `favorite_tags`, `favorite_categories`, `sensitive_categories_opt_in`, `ai_usage_date`, `ai_usage_count`). `muted_sources`, `favorite_tags`, `favorite_categories` хранятся как JSON-строки. `ai_usage_date` и `ai_usage_count` используются для дневной квоты ИИ-саммари.

**saved_filters:** Сохранённые фильтры (`id`, `user_id`, `name`, `filter_payload`, `notifications_enabled`, `created_at`). `filter_payload` хранится как JSON-строка.

**plans:** Тарифы подписки (`id`, `name`, `price`, `currency`, `period`, `features`). Справочник засеян значениями `monthly` (250 ₽ / месяц) и `annual` (2400 ₽ / год).

**subscriptions:** Платные подписки пользователей (`id`, `user_id`, `owner_slot` (уникальный), `plan_id`, `started_at`, `expires_at`, `auto_renew`, `payment_method_token`, `created_at`). Поле `owner_slot` гарантирует, что у пользователя не может быть одновременно двух активных или инициированных подписок. Это не таблица уведомлений о тегах, а именно платная подписка.

**payments:** Платежи (`id`, `subscription_id`, `user_id`, `request_key`, `fingerprint`, `amount`, `currency`, `period`, `status`, `created_at`, `paid_until`). Статусы: `pending`, `succeeded`, `failed`, `refunded`.

**payment_events:** Идемпотентность вебхуков (`event_id`, `payment_id`).

**user_sessions:** Активные сессии и хеши refresh-токенов (`id`, `user_id`, `refresh_token_hash`, `device_info`, `created_at`, `expires_at`, `is_active`). Хранится sha256-хэш refresh-токена, не сам токен.

**password_reset_tokens:** Одноразовые токены сброса пароля (`id`, `user_id`, `token_hash`, `created_at`, `expires_at`, `used`). Используются эндпоинтами `/api/auth/password-reset/request` и `/api/auth/password-reset/confirm`. Отдельной таблицы `account_change_requests` нет — смена email и пароля выполняется сразу, без отложенного подтверждения.

**idempotency_keys:** Ключи идемпотентности (`user_id`, `endpoint`, `key`, `request_hash`, `response`, `created_at`). Используются декоратором `@idempotent(...)` для `POST /api/auth/register` и `POST /api/news`. Срок хранения — 24 часа.

**news_hashes:** Разреженные векторы текста (`news_id` PK, `vector` JSON). Заполняется при ingestion для нечёткой дедупликации. Используется `dedup.near_duplicate`.

**user_request_windows:** Скользящее окно запросов пользователя (`user_id` PK, `accepted` JSON). Используется `enforce_user_rate_limit` для квоты 60 запросов/минуту.

# 3. Слой серверной части (Backend FastAPI)

Серверная часть построена по модульному принципу. По умолчанию используется SQLite (`backend/news_aggregator.db` или путь из `DB_PATH`); при настроенном `DATABASE_URL` поддерживается PostgreSQL. Все сессии синхронные (SQLAlchemy `Session`), асинхронных сессий нет. Асинхронность FastAPI используется только на уровне обработчиков (`async def` для lifespan, вебхука подписок, middleware); блокирующие операции вынесены в `asyncio.to_thread` там, где это важно (например, инициализация БД, пересчёт подписок).

- `backend/main.py`: сборка приложения, роутеры, middleware, обработчики исключений (`database_error`, `validation_error`), lifespan (инициализация БД, retry-подключение, планировщик, цикл пересчёта подписок), CSP и security-заголовки, раздача SPA при наличии `frontend-dist`.
- `backend/app/config.py`: настройки через `pydantic-settings` (JWT, CORS, лимиты, дедупликация, Telegram, платежи, реклама). В `model_post_init` — валидация безопасности (небезопасный `SECRET_KEY`, `REQUIRE_POSTGRES` без PostgreSQL, `DEMO_MODE` вместе с `REQUIRE_POSTGRES`).
- `backend/db/database.py`: `SessionLocal`, `get_db`, `init_db`, миграция `migrate_news_dedup` (добавление `original_url_key`, `image_url`, `telegram_metadata`).
- `backend/db/session.py`: сборка `Engine`, `DatabaseUnavailable`, `is_unavailable` (SQLite-коды, `OperationalError`, `PoolTimeout`), backoff на `do_connect`, `pool_pre_ping`.
- `backend/db/models.py`: ORM-модели.
- `backend/db/migrations/__init__.py`: миграция ключей дедупликации.
- `backend/db/migrations/subscriptions.py`: идемпотентная миграция таблиц подписок (запуск `python -m backend.db.migrations.subscriptions`).
- `backend/db/seed.py`: детерминированное заполнение справочников, источников, пользователей и 120 новостей (RNG с фиксированным seed). Демо-аккаунты: `admin@pulsenews.local` / `Admin123!`, `user@pulsenews.local` / `Demo123!`, `premium@pulsenews.local` / `Demo123!`. В `DEMO_MODE=false` демо-аккаунты при запуске деактивируются.
- `backend/app/security.py`: PBKDF2-HMAC-SHA256 для паролей, HS256 JWT, `create_user_session`, `rotate_refresh_token`, `get_current_user`, `get_current_user_optional`, `ensure_owner`, `require_role`, `require_admin`, `premium_access`, `require_premium`.
- `backend/app/rate_limiter.py`: `LoginRateLimiter` — защита от перебора пароля (по IP и email, 5 попыток, 5 минут блокировки).
- `backend/app/user_rate_limit.py`: `enforce_user_rate_limit` — 60 запросов/минуту на пользователя через `user_request_windows`.
- `backend/app/idempotency.py`: декоратор `@idempotent(...)` и зависимость `read_key` (заголовок `Idempotency-Key`), шифрование ответов через Fernet.
- `backend/app/net_guard.py`: `ensure_public_url` — защита от SSRF (схемы, резолвинг, проверка диапазонов).
- `backend/app/schemas.py`: Pydantic-схемы запросов/ответов.
- `backend/app/frontend.py`: раздача SPA-сборки (fallback на `index.html` для не-API маршрутов, заголовки кэширования и `X-Robots-Tag`).
- `backend/config/ads.py`, `backend/config/database.py`, `backend/config/dedup.py`: группы настроек.
- `backend/ml_models/service.py`: эвристический ML-сервис (`heuristic-mvp-1.0`) с `MLCircuitBreaker`. Определяет язык, регион, категорию, теги, кликбейт, дату, генерирует экстрактивное саммари.
- `backend/ml_models/dedup.py`: нормализация URL (`normalize_url`, `url_key`), `content_hash`, `exact_duplicate`, `vectorize` (стемминг, разреженный вектор), `near_duplicate`, `cluster_news`.
- `backend/parsers/base.py`: `BaseParser` (rate-limit по домену, retry с backoff, `standardize_item`), `RSSParser`, `HTMLParser`, `APIParser`, `TelegramParser`, `get_parser_for_source`.
- `backend/parsers/web_parser.py`: загрузка с SSRF-проверкой (`_fetch`), `_parse_feed`, `_parse_html_single_article`, `_parse_html_listing`, `_discover_feed_url`, `is_likely_article`, удаление бойлерплейта (`is_boilerplate`, `UNWANTED_SELECTORS`), `enrich_draft_if_needed`.
- `backend/parsers/telegram_parser.py`: `parse_telegram_detailed` (публичный предпросмотр `t.me/s/{handle}` или MTProto через Telethon), `extract_channel_handle`, `_make_draft`, работа с `entities` в UTF-16.
- `backend/parsers/runner.py`: `parse_source`, `parse_all_active`, `parse_all_telegram`, `parse_source_by_id`, `test_parse_url`, `_process_draft`, `_mark_deleted`, `_savepoint` (обход legacy-транзакций SQLite).
- `backend/parsers/scheduler.py`: `BackgroundScheduler` (`APScheduler`), job `parse-all`, интервал `SCHEDULER_INTERVAL_MINUTES` (по умолчанию 30 минут), включается `ENABLE_SCHEDULER`.
- `backend/services/parsing.py`: `run_parsing`, `sync_markdown_sources_to_db`, `load_sources_from_markdown`, CLI `python -m backend.services.parsing`.
- `backend/services/payment.py`: локальный имитатор платежей (`test` / `disabled`), `charge`, `decode_event` (HMAC-подпись), `PaymentNotification`.
- `backend/services/subscription.py`: `checkout`, `cancel`, `webhook`, `renew`, `renew_due`, `current`, `has_access`, `describe`, `period_end`.
- `backend/api/auth.py`, `backend/api/news.py`, `backend/api/bookmarks.py`, `backend/api/users.py`, `backend/api/admin.py`, `backend/api/sources.py`, `backend/api/categories.py`, `backend/api/tags.py`, `backend/api/regions.py`, `backend/api/languages.py`, `backend/api/ml.py`, `backend/api/parser.py`, `backend/api/subscriptions.py`, `backend/api/ads.py`, `backend/api/health.py`: REST-эндпоинты.

# 4. Слой клиентской части

Клиентская часть — SPA на React 18 + Vite. Стилизация — Tailwind CSS в единой тёмной дизайн-системе (палитра acid/moss/ink, glitch-эффекты, dither-текстуры). Маршрутизация — React Router v6.

**Контекст и утилиты:**
- `frontend/src/context/AuthContext.jsx`: хранение пользователя, `login`, `register`, `logout`, `refreshUser`, `hasRole`. Подписка на `pn:auth-expired`.
- `frontend/src/lib/api.js`: обёртка `fetch`, добавление `Authorization` (или `X-PulseNews-Authorization` при `USE_PULSE_HEADER`), автообновление по `refresh_token`, диспатч `pn:auth-expired`, `downloadFile`, `formatDate`, `timeAgo`, `plural`, `ApiError`.
- `frontend/src/api/subscriptions.js`: `LOCAL_PLANS`, `COMPARISON_ROWS`, `fetchPlans`, `fetchMySubscription`, `createSubscription`, `cancelSubscription`, `rememberCheckout`, `takeRememberedCheckout`, форматтеры.

**Компоненты:**
- `Navbar` — шапка, поиск, навигация, меню аккаунта, мобильное меню.
- `Footer` — подвал с четырьмя колонками ссылок и модальными окнами «О сервисе» / «Манифест».
- `Layout` — каркас: шапка, подвал, рекламные слоты (top / side / bottom), FX-эффекты.
- `ProtectedRoute` — guard для защищённых маршрутов и проверки ролей.
- `NewsCard` — карточка новости (обычная и featured), закладка, шеринг.
- `NewsSummary` — блок ИИ-саммари с кнопкой генерации.
- `FilterBar` — панель фильтров ленты (теги, регион, язык, источник, даты, поиск).
- `ShareModal` — модальное окно шеринга (Telegram, VK, WhatsApp, X, копирование ссылки).
- `AdBanner`, `AdSlot` — рекламные блоки (скрываются для `premium` и `admin`).
- `GlobePlanet` — интерактивный canvas-глобус на главной.
- `PaymentModal` — модальное окно демо-оплаты (согласие с офертой, выбор результата платежа).
- `PricingCard` — карточка тарифа.
- `SubscriptionSummary` — блок сводки о подписке в профиле.
- `FeatureCompare` — таблица сравнения Free vs Premium.
- `PageHeader` — заголовок страницы с eyebrow и actions.
- `EmptyState`, `ConfirmModal`, `InfoContent` (About/Manifest), `Icons`.

**Страницы:**
- `HomePage` (`/`) — hero, статистика, вкладки «Все новости» / «Рекомендации», `FilterBar`, лента.
- `NewsDetailPage` (`/news/:id`) — заголовок, метаданные, теги, параграфы, блок источника, «Сюжет», «Похожие», `NewsSummary`.
- `AuthPage` (`/auth`) — вход / регистрация / восстановление пароля, демо-вход.
- `PremiumPage` (`/premium`, `/subscription`) — тарифы, сравнение, FAQ, правовая информация, `PaymentModal`, экраны активной подписки и успеха.
- `BookmarksPage` (`/bookmarks`) — список закладок.
- `HistoryPage` (`/history`) — история чтения.
- `ProfilePage` (`/profile`) — смена пароля и email, любимые теги, скрытые источники, активные сессии, аватар и никнейм (локально), сводка подписки.
- `AdminPage` (`/admin`) — вкладки «Теги», «Источники», «Пользователи», «Состояние системы», карточки показателей, кнопка запуска парсинга.
- `AboutPage` (`/about`), `ManifestPage` (`/manifest`), `ContactsPage` (`/contacts`), `LegalPage` (`/privacy`, `/data-policy`, `/legal`, `/terms`).
- `ForbiddenPage` (`/403`), `NotFoundPage` (`/404` и `*`).

# 5. Потоки данных (Data Flows)

## 5.1. Сбор и обработка контента

1. Планировщик (`backend/parsers/scheduler.py`) по расписанию вызывает `run_parsing`; также запуск доступен вручную из CLI (`python -m backend.services.parsing`) и через API (`POST /api/admin/parse`, `POST /api/sources/{id}/parse`, `POST /api/parser/run-*`).
2. Парсер выбирается по `Source.type` и URL (`get_parser_for_source`). Веб-загрузка проходит `ensure_public_url` (SSRF-проверка, схемы `http`/`https`, запрет учётных данных и приватных адресов) на каждом шаге редиректов. Разбор `robots.txt` в текущей версии не выполняется. Таймаут — `DEFAULT_PARSE_TIMEOUT` (10 с); ретраи 429/5xx — экспоненциальный backoff (`backoff_factor=0,5`, до 3 попыток); межзапросная задержка к одному домену — не менее `rate_limit_delay` (0,5 с).
3. Черновик нормализуется: `title`, `content`, `snippet`, `original_url`, `image_url`, `published_at`. Извлекаются RSS/Atom-элементы (`item`, `entry`), HTML-статья или HTML-лента. Удаляется бойлерплейт (соцсети, реклама, копирайты, фото-кредиты) и нерелевантные DOM-элементы.
4. Вычисляются `url_key = sha256(normalize_url(original_url))` и `content_hash = sha256(url_key + "\n" + title + "\n" + content)`. Точный дубль по URL/хешу не вставляется; для Telegram дополнительно проверяется `external_message_id`.
5. ML-сервис (`analyze`) определяет язык, регион, категорию, теги (до 5), `clickbait_score`, `is_explicit`, дату. При открытом `MLCircuitBreaker` возвращается fallback-анализ (`category="Общество"`, `region="Мир"`, `tags=["Общество"]`, `is_fallback=true`).
6. Нечёткая дедупликация (`near_duplicate`): косинус по разреженным векторам (стемминг, стоп-слова, `max(0.28 * title + 0.72 * body, ...)`), окно `DEDUP_WINDOW_HOURS` (по умолчанию 168). В режиме `apply` при совпадении материалы объединяются в кластер (`cluster_id`, `canonical_news_id`); при `dry-run` — только лог; при `off` — только URL-проверка.
7. Новость сохраняется в `news` с привязкой к источнику, категории, региону, тегам; при необходимости создаётся `NewsFingerprint`. Вставка выполняется в savepoint; при `IntegrityError` — повторный поиск дубликата. При ошибке источника в `parse_source` источник помечается `status="error"`, остальные продолжают обработку.

## 5.2. Формирование персональной ленты

1. Клиент запрашивает `GET /api/news` с параметрами фильтрации. Для авторизованного пользователя добавляется `Authorization` (или `X-PulseNews-Authorization`).
2. Сервер извлекает пользователя (если авторизован) и его `UserPreference` (скрытые источники, любимые теги). Выборка ограничена `content_status="active"` и `canonical_news_id IS NULL`.
3. Применяются фильтры: `category_id`, `tag_id`, `region_id`, `language_code`, `source_id`, `date_from`, `date_to`, `query`. Для авторизованного применяется фильтр `muted_sources`.
4. `sort_by`: `recent` — по `published_at DESC`; `popular` — по `views_count DESC`, `published_at DESC`; `recommendations` — при наличии `favorite_tags` у пользователя фильтрация по ним с сортировкой по дате, иначе — по дате.
5. Порядок «не более двух материалов одного источника подряд» (`_diversify`).
6. При включённом `FEED_CACHE_TTL_SECONDS > 0` первая страница анонимного запроса без параметров кешируется в `app.state.default_feed`; в ответе выставляется заголовок `X-Feed-Cache: HIT|MISS`.
7. Квота: 60 запросов в скользящую минуту на пользователя (`enforce_user_rate_limit`), 429 + `Retry-After` при превышении.
8. Ответ — `NewsFeedResponse` с полями `items`, `total`, `page`, `limit`, `total_pages`, `next_cursor`.

# 6. API-спецификация

**Базовый URL:** `http://localhost:8000/api`
**Swagger UI:** `http://localhost:8000/api/docs`
**Схема OpenAPI:** `http://localhost:8000/api/openapi.json`
**Проверка состояния:** `http://localhost:8000/api/health`
**Формат:** JSON, кодировка UTF-8.
**Авторизация:** `Authorization: Bearer <access_token>` локально. В облачном образе — `X-PulseNews-Authorization: Bearer <access_token>` (флаг `USE_PULSE_HEADER`). В Swagger — кнопка **Authorize → PulseNewsBearer**.

Формат ошибок: поле `detail`. Для 422 `detail` — список `{loc, type, msg}`; `msg` всегда `"Invalid value"` (детали не раскрываются). Для 429 может присутствовать заголовок `Retry-After` в секундах.

## 6.1 Служебные

| Метод | Путь | Доступ | Описание |
| --- | --- | --- | --- |
| GET | `/api/health` | публичный | Готовность приложения и БД. Ответ: `{db, status, version, ml_status, news, sources, users, categories, tags}`. При недоступной БД — 503 `{db: "down"}` |
| GET | `/` | публичный | Возвращается только при отсутствии SPA-сборки (`frontend-dist`). В Docker-образе и на стенде `/` обслуживает SPA |

Пример ответа `/api/health`:

```json
{
  "db": "up",
  "status": "ok",
  "version": "1.0.0",
  "ml_status": "CLOSED",
  "news": 120,
  "sources": 16,
  "users": 3,
  "categories": 7,
  "tags": 24
}
