## 1. Общая компонентная диаграмма

https://drive.google.com/file/d/1lCmgyK0IdYvg4zgg08HIBsXD0f9-L-Fk/view?usp=sharing

<img width="1728" height="1146" alt="2ff61883-26b9-4468-b97f-e8b7e3d01eeb" src="https://github.com/user-attachments/assets/d053021a-8a88-493b-ac61-084cc4d3e14c" />

## 2. СХЕМА БД

<img width="2301" height="1989" alt="0e6caf1d-3c89-4156-802a-8b8f1cb4a035" src="https://github.com/user-attachments/assets/34d54edf-aa06-4c70-a839-3b21eb0e7966" />

https://dbdiagram.io/d/6acb88b227cfb7f1bcd500ac

# 2.1 Основные таблицы

**roles:** Справочник ролей пользователей (id, name, description). Примеры значений name: guest, user, premium, admin.

**users:** Учетные записи пользователей (id, email, password_hash, role_id, status, created_at, updated_at). Статусы: active, inactive, banned.

**sources:** Источники данных для парсинга (id, type, url, name, parse_frequency, status, last_parsed_at, legal_consent_flag, editorial_policy_url, geo_scope, source_quality_score, telegram_channel_id, access_method, consent_version, encrypted_credentials). Типы: web, telegram. Статусы: active, paused, error. Методы доступа: bot_admin, api_access, scraper.

**news:** Нормализованные новости с метаданными (id, source_id, category_id, region_id, title, snippet, content, original_url, content_hash, published_at, created_at, cluster_id, canonical_news_id, external_message_id, forward_source_channel_id, language_code, is_explicit, clickbait_score, pii_redaction_status, views_count, embedding_vector).

**regions:** Справочник регионов охвата новостей (id, name, code). Код может быть ISO или внутренним.

**categories:** Основные рубрики новостей (id, name, slug).

**tags:** Детальные теги для классификации (id, name, slug, is_system). Флаг is_system системные (управляемые админами) и пользовательские теги.

**news_categories:** Связь новостей с категориями Many-to-Many (news_id, category_id).

**news_tags:** Связь новостей с тегами Many-to-Many (news_id, tag_id).

**ml_classifications:** Результаты автоматической классификации новостей ML-моделью (id, news_id, predicted_topic, confidence_score, model_version, processed_at).

**bookmarks:** Закладки (избранное) пользователей (id, user_id, news_id, created_at).

**view_history:** История просмотров новостей пользователями с метриками вовлеченности (id, user_id, news_id, viewed_at, dwell_ms, viewport_position).

**user_consents:** Юридические согласия пользователей на обработку данных GDPR/152-ФЗ (id, user_id, terms_version, personal_data_consent, marketing_consent, accepted_at, ip_hash).

**user_preferences:** Персональные настройки контента пользователя (user_id, muted_sources, sensitive_categories_opt_in).

**saved_filters:** Сохраненные пользовательские фильтры для умной ленты (id, user_id, name, filter_payload, notifications_enabled, created_at).

**subscriptions:** Подписки пользователей на уведомления об обновлениях (id, user_id, target_type, target_id, created_at). Цели: tag, category, source.

**premium_subscriptions:** Учет платных подписок пользователей (id, user_id, start_date, end_date, status). Статусы: active, expired, cancelled.

**user_sessions:** Активные сессии и хеши refresh-токенов для безопасности (id, user_id, refresh_token_hash, device_info, created_at, expires_at, is_active).

**account_change_requests:** Защищенные запросы на изменение данных аккаунта (смена email, пароля, удаление) с одноразовыми токенами (id, user_id, change_type, new_email, token_hash, created_at, expires_at, is_completed).

# 3. Слой серверной части (Backend FastAPI)

Серверная часть спроектирована по модульному принципу:

- `backend/app/config.py`: Управление переменными окружения, настройками CORS, JWT-ключами.
- `backend/db/database.py`: Подключение к SQLite через SQLAlchemy с поддержкой асинхронных и синхронных сессий.
- `backend/db/models.py`: Декларативные ORM-модели.
- `backend/app/security.py`: Криптографические алгоритмы (хэширование паролей, выпуск и верификация access/refresh токенов, зависимость `get_current_user`, проверка ролей).
- `backend/app/schemas.py`: Pydantic-схемы валидации входных и выходных данных (DTO).
- `backend/ml_models/service.py`: Сервис анализа контента, классификации.
- `backend/parsers/`: Модули сбора информации с веб-сайтов и Telegram.
- `backend/api/`: REST-эндпоинты (авторизация, CRUD справочников, лента новостей, закладки, администрирование).

# 4. Слой клиентской части

Клиентская часть построена на базе современного стека:

- React 18 + Vite для быстрой сборки и HMR.
- Tailwind CSS для адаптивной, элегантной стилизации в единой дизайн-системе.
- React Router для декларативной маршрутизации с защитой страниц (Protected Routes).
- Context API (`AuthContext`) для глобального управления состоянием аутентификации, токенами и правами пользователя.
- Компонентная структура:
  - `Navbar`: главная навигационная панель, поиск, бейджи, вход/выход, переключение демо-пользователей.
  - `NewsCard`: карточка новости с тегами, источником, временем чтения, кнопками «В закладки» и «Поделиться».
  - `FilterBar`: плавающая панель фильтрации по категориям, тегам, регионам, языкам и источникам.
  - `ShareModal`: модальное окно для отправки новости в соцсети (Telegram, VK, WhatsApp, Copy Link).

# 5. Потоки Данных (Data Flows)

## 5.1. Сбор и обработка контента

1. Планировщик вызывает модуль парсинга (`backend/parsers/web_parser.py`).
2. Парсер запрашивает RSS/HTML источника с соблюдением таймаутов (10 сек) и robots.txt.
3. Данные нормализуются: формируется заголовок, текст, ссылка, дата.
4. Вычисляется `content_hash`. Если новость уже существует — дубль игнорируется.
5. ML-сервис определяет релевантные теги, категорию, язык и регион новости.
6. Новость сохраняется в БД `news` с привязкой к тегам и источнику.

## 5.2. Формирование персональной ленты

1. Клиент делает запрос `GET /api/news` с параметрами фильтрации и токеном авторизации.
2. Сервер извлекает профиль пользователя (если авторизован) и его настройки (любимые теги, скрытые источники).
3. Применяются фильтры по категориям, датам, языкам, полнотекстовому поиску.
4. При режиме `sort_by=recommendations` статьи ранжируются с приоритетом по предпочтениям пользователя.
5. Ответ отдается клиенту с метаданными пагинации.

# 6. API-спецификация

**Базовый URL:** http://localhost:8000/api  
**Swagger UI:** http://localhost:8000/api/docs  
**Формат:** JSON, кодировка UTF-8.  
**Авторизация:** `Authorization: Bearer <access_token>`.

## 6.1 Служебные

| Метод | Путь | Доступ | Описание |
| --- | --- | --- | --- |
| GET | /api/health | публичный | Статус, версия, количество сущностей |
| GET | / | публичный | Информация о сервисе и ссылки на docs |

Пример ответа для `/api/health`:

```json
{
  "status": "ok",
  "version": "1.0.0",
  "news": 120,
  "sources": 8,
  "users": 4,
  "categories": 7,
  "tags": 24
}

## 6.2 Аутентификация (/api/auth)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| POST | `/register` | публичный | Регистрация, возвращает токены и профиль |
| POST | `/login` | публичный | Вход по email/паролю |
| POST | `/refresh` | публичный (refresh token) | Новый access-токен |
| POST | `/logout?all_devices=false` | авторизованный | Отзыв текущей или всех сессий |
| GET | `/me` | авторизованный | Текущий профиль |
| POST | `/change-password` | авторизованный | Смена пароля, отзыв всех сессий |
| GET | `/sessions` | авторизованный | Активные сессии |
| DELETE | `/sessions/{id}` | авторизованный | Отозвать сессию |
| POST | `/password-reset/request` | публичный | Запрос сброса; в DEMO_MODE возвращает reset_token |
| POST | `/password-reset/confirm` | публичный | Установка нового пароля по токену |

### Регистрация

**Запрос:**

```http
POST /api/auth/register
Content-Type: application/json
```

```json
{
  "email": "newuser@example.com",
  "password": "Secure123!",
  "consent": true
}
```

**Ответ 201:**

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "refresh_token": "eyJ...",
  "user": {
    "id": 5,
    "email": "newuser@example.com",
    "role_id": 2,
    "role": {"id": 2, "name": "user", "description": "..."},
    "status": "active",
    "created_at": "2026-10-26T16:00:00"
  }
}
```

**Ошибки:** 400 — email занят или нет согласия; 422 — слабый пароль/некорректный email.

### Вход

**Запрос:**

```http
POST /api/auth/login
```

```json
{
  "email": "user@pulsenews.local",
  "password": "Demo123!"
}
```

**Ответ:** 200 — токены и профиль; 401 — неверный email/пароль; 403 — аккаунт заблокирован.

### Сброс пароля (демо)

**Запрос:**

```http
POST /api/auth/password-reset/request
```

```json
{
  "email": "user@pulsenews.local"
}
```

**В DEMO_MODE=true ответ:**

```json
{
  "message": "Если аккаунт существует, ссылка для восстановления будет отправлена.",
  "reset_token": "F8s...",
  "expires_in_minutes": 15
}
```

**Запрос подтверждения:**

```http
POST /api/auth/password-reset/confirm
```

```json
{
  "token": "F8s...",
  "new_password": "NewPass123!"
}
```

---

## 6.3 Новости (/api/news)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| GET | `/news` | публичный | Лента с фильтрами и пагинацией |
| GET | `/news/{id}` | публичный | Карточка новости, инкремент просмотров |
| GET | `/news/{id}/similar` | публичный | Похожие материалы / сюжет |
| POST | `/news/{id}/summary` | авторизованный | ИИ-саммари с дневной квотой |
| GET | `/news/{id}/share` | публичный | Ссылки для соцсетей |

### Параметры ленты

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| page | int | 1 | Номер страницы |
| limit | int | 12 | Размер страницы, максимум 50 |
| q | string | — | Поиск по заголовку, тексту, сниппету |
| category_id | int | — | Категория |
| tag_id | int | — | Тег |
| region_id | int | — | Регион |
| language_code | string | — | ru, en, zh |
| source_id | int | — | Источник |
| date_from / date_to | ISO datetime | — | Диапазон публикации |
| sort_by | enum | recent | recent, popular, recommendations |

**Ответ:**

```json
{
  "items": [
    {
      "id": 1,
      "title": "Российские разработчики представили открытую платформу...",
      "snippet": "Отраслевые эксперты отмечают...",
      "content": "Полный текст...",
      "original_url": "https://pulsenews.example/news/1",
      "published_at": "2026-10-26T16:00:00",
      "created_at": "2026-10-26T16:00:01",
      "views_count": 128,
      "clickbait_score": 0.0,
      "is_explicit": false,
      "language_code": "ru",
      "cluster_id": null,
      "canonical_news_id": null,
      "content_status": "active",
      "source": {"id": 6, "name": "Код Дурова", "type": "telegram"},
      "category": {"id": 1, "name": "Технологии", "slug": "technology"},
      "region": {"id": 4, "name": "Европа", "code": "eu"},
      "tags": [{"id": 1, "name": "ИИ", "slug": "ai", "is_system": true}],
      "is_bookmarked": false
    }
  ],
  "total": 111,
  "page": 1,
  "limit": 12,
  "total_pages": 10,
  "next_cursor": 2
}
```

### ИИ-саммари

**Запрос:**

```http
POST /api/news/1/summary
Authorization: Bearer <token>
```

**Ответ 200:**

```json
{
  "news_id": 1,
  "title": "...",
  "summary": "Краткая выжимка...",
  "key_points": ["Первый факт", "Второй факт", "Третий факт"],
  "model_version": "heuristic-mvp-1.0",
  "quota_left": 4
}
```

**Ошибки:** 401 — гость; 429 — квота исчерпана (5/день для user, 50/день для premium/admin).

### Шаринг

**Ответ:**

```json
{
  "news_id": 1,
  "title": "...",
  "url": "http://localhost:5173/news/1",
  "telegram_url": "https://t.me/share/url?url=...",
  "vk_url": "https://vk.com/share.php?url=...",
  "whatsapp_url": "https://api.whatsapp.com/send?text=...",
  "twitter_url": "https://twitter.com/intent/tweet?url=..."
}
```

---

## 6.4 Справочники

Для regions, languages, categories, tags набор операций одинаковый.

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| GET | `/api/{catalog}` | публичный | Список |
| GET | `/api/{catalog}/{id}` | публичный | Одна запись |
| POST | `/api/{catalog}` | admin | Создание |
| PUT | `/api/{catalog}/{id}` | admin | Обновление |
| DELETE | `/api/{catalog}/{id}` | admin | Удаление (409, если используется) |

**Пример создания региона:**

```http
POST /api/regions
Authorization: Bearer <admin_token>
```

```json
{
  "name": "Тестовый регион",
  "code": "test-region",
  "description": "Описание"
}
```

---

## 6.5 Источники (/api/sources)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| GET | `/sources` | публичный | Список источников |
| GET | `/sources/{id}` | публичный | Один источник |
| POST | `/sources` | admin | Создание |
| PUT | `/sources/{id}` | admin | Обновление (статус, частота и т.д.) |
| DELETE | `/sources/{id}` | admin | Удаление (409, если есть новости) |
| POST | `/sources/{id}/parse` | admin | Ручной запуск парсинга |

**Пример создания:**

```http
POST /api/sources
Authorization: Bearer <admin_token>
```

```json
{
  "type": "web",
  "url": "https://example.com/rss",
  "name": "Example",
  "parse_frequency": 60,
  "status": "active",
  "legal_consent_flag": true,
  "geo_scope": "Россия",
  "source_quality_score": 0.8
}
```

---

## 6.6 Закладки (/api/bookmarks)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| GET | `/bookmarks` | авторизованный | Список закладок |
| POST | `/bookmarks` | авторизованный | Добавить `{"news_id": 1}` |
| DELETE | `/bookmarks/{news_id}` | авторизованный | Удалить |
| GET | `/bookmarks/export?format=csv|json` | premium/admin | Экспорт |

**Ошибки:** 401 — гость; 403 — экспорт на неподходящем тарифе; 409 — лимит 1000 закладок.

---

## 6.7 Профиль (/api/users)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| GET | `/users/preferences` | авторизованный | Интересы и скрытые источники |
| PUT | `/users/preferences` | авторизованный | Обновление интересов |
| GET | `/users/history?limit=50` | авторизованный | История просмотров |
| GET | `/users/saved-filters` | авторизованный | Сохранённые фильтры |
| POST | `/users/saved-filters` | авторизованный | Создать фильтр |
| DELETE | `/users/saved-filters/{id}` | авторизованный | Удалить фильтр |

**Пример обновления:**

```http
PUT /api/users/preferences
Authorization: Bearer <token>
```

```json
{
  "favorite_tags": [1, 2, 4],
  "favorite_categories": [1],
  "muted_sources": [3],
  "sensitive_categories_opt_in": false
}
```

---

## 6.8 Администрирование (/api/admin)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| GET | `/admin/stats` | admin | Сводная статистика |
| GET | `/admin/users` | admin | Пользователи |
| PUT | `/admin/users/{id}` | admin | Роль/статус/компания |
| POST | `/admin/parse` | admin | Запуск парсинга всех активных источников |
| GET | `/admin/sources/health` | admin | Состояние парсеров |

**Пример статистики:**

```json
{
  "news_total": 120,
  "news_published_today": 1,
  "sources_total": 8,
  "sources_active": 8,
  "users_total": 4,
  "categories_total": 7,
  "tags_total": 24,
  "bookmarks_total": 14,
  "views_total": 380586,
  "last_parse_at": "2026-10-26T16:20:00"
}
```

---

## 6.9 ML (/api/ml)

| Метод | Путь | Доступ | Описание |
|-------|------|--------|----------|
| POST | `/ml/analyze` | публичный | Определить язык, регион, категорию, теги, кликбейт |
| POST | `/ml/summary` | публичный | Извлечь саммари из переданного текста |

**Пример запроса:**

```http
POST /api/ml/analyze
```

```json
{
  "title": "Нейросеть установила рекорд",
  "content": "Искусственный интеллект ..."
}
```

**Пример ответа:**

```json
{
  "language": "ru",
  "region": "Россия",
  "category": "Технологии",
  "tags": ["ИИ", "Нейросети"],
  "clickbait_score": 0.0,
  "is_explicit": false,
  "estimated_read_time_min": 2,
  "published_at": "2026-10-26T16:30:00"
}
```

---

## 6.10 Коды ошибок

| Код | Значение |
|-----|----------|
| 200 / 201 / 204 | Успех |
| 400 | Некорректный запрос, дубликат, нарушение бизнес-правила |
| 401 | Нет токена / токен недействителен / сессия отозвана |
| 403 | Недостаточно прав (RBAC) |
| 404 | Сущность не найдена |
| 409 | Конфликт (лимит, используемая сущность) |
| 422 | Ошибка валидации Pydantic |
| 429 | Превышена квота ИИ-саммари |
| 500 | Внутренняя ошибка |