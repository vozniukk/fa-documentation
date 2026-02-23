# Фаза 1: Справочник REST API

Полное описание всех endpoints Фазы 1 с примерами запросов и ответов.

---

## Auth Service (port 8081)

Сервис отвечает за Google OAuth2 интеграцию и генерацию JWT токенов.

**Base URL:** `https://api.voznjuk.net` (или `http://localhost:8080` для локальной разработки)

**Все endpoints через API Gateway маршрутизируются автоматически.**

---

### 1. POST /auth/google/callback

Callback endpoint для Google OAuth2. Обменивает authorization code на JWT токены.

**Описание:**
- Получает authorization code от Google
- Обменивает на access token от Google
- Парсит Google token для получения email и профиля
- Регистрирует/обновляет пользователя в БД (с ролью GUEST если новый)
- Генерирует JWT токены (access + refresh)

**Требует:** Публичный endpoint (без JWT авторизации)

**HTTP Method:** `POST`

**URL:** `/auth/google/callback`

**Content-Type:** `application/json`

**Request Body:**
```json
{
  "code": "4/0AY0e-g5Z...здесь длинный код от Google...",
  "state": "random_state_value"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyQGdtYWlsLmNvbSIsImlhdCI6MTcwODY4Njk2MCwiZXhwIjoxNzA4Njg3ODYwLCJyb2xlcyI6WyJHVUVTVCJdfQ.signature",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyQGdtYWlsLmNvbSIsImlhdCI6MTcwODY4Njk2MCwiZXhwIjoxNzA5MjkxNzYwfQ.signature",
  "token_type": "Bearer",
  "expires_in": 900,
  "user_email": "user@gmail.com"
}
```

**Response (400 Bad Request):**
```json
{
  "error": "invalid_code",
  "error_description": "The authorization code is invalid or expired",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (401 Unauthorized):**
```json
{
  "error": "unauthorized",
  "error_description": "Google OAuth2 authentication failed",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (429 Too Many Requests):**
```json
{
  "error": "rate_limit_exceeded",
  "error_description": "Too many attempts. Please try again later.",
  "retry_after": 300
}
```

**Response (500 Internal Server Error):**
```json
{
  "error": "internal_error",
  "error_description": "Failed to process authentication",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**JWT Token Claims (decoding с https://jwt.io):**
```json
{
  "sub": "user@gmail.com",
  "email": "user@gmail.com",
  "full_name": "User Full Name",
  "roles": ["GUEST"],
  "iat": 1708686960,
  "exp": 1708687860
}
```

**curl пример:**
```bash
curl -X POST https://api.voznjuk.net/auth/google/callback \
  -H "Content-Type: application/json" \
  -d '{
    "code": "4/0AY0e-g5Z...",
    "state": "abc123"
  }'
```

**Postman пример:**
```
Method: POST
URL: {{base_url}}/auth/google/callback
Headers:
  Content-Type: application/json
Body (raw JSON):
  {
    "code": "{{google_auth_code}}",
    "state": "{{state_value}}"
  }
```

---

### 2. POST /auth/refresh

Обновить access token используя refresh token.

**Описание:**
- Получает refresh token
- Валидирует что он существует и не истек
- Генерирует новый access token
- Если включена rotation - генерирует новый refresh token

**Требует:** Публичный endpoint (но обычно используется с refresh token)

**HTTP Method:** `POST`

**URL:** `/auth/refresh`

**Content-Type:** `application/json`

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...новый токен...",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token_expires_in": 604800
}
```

**Response (401 Unauthorized):**
```json
{
  "error": "invalid_token",
  "error_description": "Refresh token is invalid, expired, or revoked",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (400 Bad Request):**
```json
{
  "error": "bad_request",
  "error_description": "Refresh token is required",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**curl пример:**
```bash
curl -X POST https://api.voznjuk.net/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }'
```

**Использование в коде (JavaScript/React):**
```javascript
// Когда access token истекает
const response = await fetch('https://api.voznjuk.net/auth/refresh', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    refresh_token: localStorage.getItem('refresh_token')
  })
});

const data = await response.json();
localStorage.setItem('access_token', data.access_token);
```

---

### 3. POST /auth/logout

Logout и инвалидировать refresh token.

**Описание:**
- Получает access token
- Инвалидирует все refresh tokens пользователя (установит revoked_at)
- Пользователь больше не может использовать этот token

**Требует:** JWT token в Authorization header

**HTTP Method:** `POST`

**URL:** `/auth/logout`

**Headers:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Request Body:** Пустой или {}

**Response (200 OK):**
```json
{
  "message": "Logged out successfully",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (401 Unauthorized):**
```json
{
  "error": "unauthorized",
  "error_description": "Missing or invalid JWT token",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**curl пример:**
```bash
curl -X POST https://api.voznjuk.net/auth/logout \
  -H "Authorization: Bearer eyJhbGc..." \
  -H "Content-Type: application/json"
```

**JavaScript/React пример:**
```javascript
const handleLogout = async () => {
  const response = await fetch('https://api.voznjuk.net/auth/logout', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${localStorage.getItem('access_token')}`
    }
  });

  if (response.ok) {
    localStorage.removeItem('access_token');
    localStorage.removeItem('refresh_token');
    window.location.href = '/login';
  }
};
```

---

## User Service (port 8082)

Сервис отвечает за управление пользователями, профилями и ролями.

---

### 1. POST /users (Internal)

Создать нового пользователя или обновить существующего.

**Описание:**
- Вызывается auth-service при первом логине пользователя
- Если пользователь существует - обновляет профиль
- Если новый - создает с ролью GUEST
- Логирует действие в audit_log

**Требует:** Internal service call (с JWT от auth-service)

**HTTP Method:** `POST`

**URL:** `/users`

**Content-Type:** `application/json`

**Headers:**
```
Authorization: Bearer <internal-jwt-token>
```

**Request Body:**
```json
{
  "email": "user@gmail.com",
  "google_id": "1234567890",
  "full_name": "John Doe",
  "profile_picture_url": "https://lh3.googleusercontent.com/..."
}
```

**Response (201 Created):**
```json
{
  "email": "user@gmail.com",
  "full_name": "John Doe",
  "roles": ["GUEST"],
  "is_active": true,
  "created_at": "2026-02-23T10:00:00Z"
}
```

**Response (200 OK - если обновлен существующий):**
```json
{
  "email": "user@gmail.com",
  "full_name": "John Doe",
  "roles": ["GUEST", "EMPLOYEE"],
  "is_active": true,
  "created_at": "2026-02-23T10:00:00Z",
  "updated_at": "2026-02-23T11:00:00Z"
}
```

---

### 2. GET /users/{email}

Получить профиль пользователя по email.

**Описание:**
- Получает профиль пользователя
- Показывает все роли пользователя
- Доступно для любого авторизованного пользователя (может смотреть чужие профили если нет ограничений)

**Требует:** JWT token в Authorization header

**HTTP Method:** `GET`

**URL:** `/users/{email}` где email = адрес пользователя

**Headers:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**URL Parameters:**
- `email` (required) - email пользователя (например, user@gmail.com)

**Response (200 OK):**
```json
{
  "email": "user@gmail.com",
  "full_name": "John Doe",
  "profile_picture_url": "https://lh3.googleusercontent.com/...",
  "roles": ["EMPLOYEE", "AUDITOR"],
  "is_active": true,
  "created_at": "2026-02-23T10:00:00Z"
}
```

**Response (401 Unauthorized):**
```json
{
  "error": "unauthorized",
  "error_description": "JWT token is missing or invalid",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (404 Not Found):**
```json
{
  "error": "user_not_found",
  "error_description": "User with email 'user@gmail.com' not found",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**curl пример:**
```bash
curl https://api.voznjuk.net/users/user@gmail.com \
  -H "Authorization: Bearer eyJhbGc..."
```

**curl для своего профиля:**
```bash
# Получить email из JWT токена и использовать
curl https://api.voznjuk.net/users/me \
  -H "Authorization: Bearer $TOKEN"
```

---

### 3. PUT /users/{email}/role

Назначить роль пользователю.

**Описание:**
- Только ADMIN может назначать роли
- Добавляет новую роль пользователю (или заменяет существующую)
- Логирует действие в audit_log с указанием кто назначил

**Требует:** JWT token с ролью ADMIN

**HTTP Method:** `PUT`

**URL:** `/users/{email}/role` где email = адрес пользователя

**Content-Type:** `application/json`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "role_name": "MANAGER"
}
```

**Response (200 OK):**
```json
{
  "email": "user@gmail.com",
  "full_name": "John Doe",
  "roles": ["MANAGER"],
  "updated_at": "2026-02-23T11:00:00Z"
}
```

**Response (400 Bad Request - неверная роль):**
```json
{
  "error": "invalid_role",
  "error_description": "Role 'SUPERUSER' does not exist. Valid roles: ADMIN, MANAGER, AUDITOR, EMPLOYEE, GUEST",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (403 Forbidden):**
```json
{
  "error": "permission_denied",
  "error_description": "Only users with ADMIN role can assign roles",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (404 Not Found):**
```json
{
  "error": "user_not_found",
  "error_description": "User with email 'user@gmail.com' not found",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**curl пример (от администратора):**
```bash
curl -X PUT https://api.voznjuk.net/users/user@gmail.com/role \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "role_name": "MANAGER"
  }'
```

**curl пример - попытка от non-admin:**
```bash
curl -X PUT https://api.voznjuk.net/users/other@gmail.com/role \
  -H "Authorization: Bearer $USER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role_name": "ADMIN"}'
# Response: 403 Forbidden
```

---

### 4. GET /users

Получить список всех пользователей (только для ADMIN).

**Описание:**
- Возвращает paginated список всех пользователей
- Только ADMIN может использовать этот endpoint
- Поддерживает фильтрацию по ролям и сортировку

**Требует:** JWT token с ролью ADMIN

**HTTP Method:** `GET`

**URL:** `/users`

**Headers:**
```
Authorization: Bearer <admin-jwt-token>
```

**Query Parameters:**
- `page` (optional, default=0) - номер страницы (0-indexed)
- `size` (optional, default=20) - размер страницы (1-100)
- `sort` (optional, default=created_at,desc) - сортировка (например, email,asc или created_at,desc)
- `role_filter` (optional) - фильтр по роли (ADMIN, MANAGER, AUDITOR, EMPLOYEE, GUEST)
- `is_active` (optional) - true/false - фильтр по активности

**Response (200 OK):**
```json
{
  "content": [
    {
      "email": "user1@gmail.com",
      "full_name": "John Doe",
      "roles": ["EMPLOYEE"],
      "is_active": true,
      "created_at": "2026-02-20T10:00:00Z"
    },
    {
      "email": "user2@gmail.com",
      "full_name": "Jane Smith",
      "roles": ["MANAGER"],
      "is_active": true,
      "created_at": "2026-02-21T15:00:00Z"
    },
    {
      "email": "user3@gmail.com",
      "full_name": "Bob Johnson",
      "roles": ["AUDITOR"],
      "is_active": true,
      "created_at": "2026-02-22T12:00:00Z"
    }
  ],
  "total_elements": 3,
  "total_pages": 1,
  "current_page": 0,
  "size": 20,
  "has_next": false,
  "has_previous": false
}
```

**Response (403 Forbidden):**
```json
{
  "error": "permission_denied",
  "error_description": "Only ADMIN users can list all users",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**Response (400 Bad Request - неверные параметры):**
```json
{
  "error": "bad_request",
  "error_description": "Page must be >= 0 and size must be between 1 and 100",
  "timestamp": "2026-02-23T10:00:00Z"
}
```

**curl примеры:**

```bash
# 1. Получить первую страницу (20 пользователей)
curl "https://api.voznjuk.net/users" \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 2. Получить вторую страницу, по 10 пользователей
curl "https://api.voznjuk.net/users?page=1&size=10" \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 3. Получить только MANAGER'ов, отсортировано по email
curl "https://api.voznjuk.net/users?role_filter=MANAGER&sort=email,asc" \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# 4. Получить активных пользователей
curl "https://api.voznjuk.net/users?is_active=true" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

---

## API Gateway (port 8080)

Главный entry point для всех запросов. Маршрутизирует на нужные сервисы и валидирует JWT.

---

### GET /actuator/health

Проверка здоровья сервиса.

**Response (200 OK):**
```json
{
  "status": "UP",
  "components": {
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 1000000000,
        "free": 500000000,
        "threshold": 10000000,
        "exists": true
      }
    },
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL",
        "validationQuery": "isValid()"
      }
    },
    "ping": {
      "status": "UP"
    }
  }
}
```

**curl пример:**
```bash
curl https://api.voznjuk.net/actuator/health
```

---

### GET /actuator/metrics

Получить список доступных метрик.

**Response (200 OK):**
```json
{
  "names": [
    "http.server.requests",
    "process.cpu.usage",
    "process.memory.usage",
    "jvm.memory.used",
    "jvm.threads.live",
    ...
  ]
}
```

---

### GET /actuator/metrics/{metric.name}

Получить метрику по имени.

**curl примеры:**
```bash
# HTTP запросы
curl https://api.voznjuk.net/actuator/metrics/http.server.requests

# CPU использование
curl https://api.voznjuk.net/actuator/metrics/process.cpu.usage

# Память
curl https://api.voznjuk.net/actuator/metrics/process.memory.usage
```

---

## HTTP Status Codes

| Code | Meaning | Когда используется |
|------|---------|-------------------|
| **200** | OK | Успешный GET/PUT запрос |
| **201** | Created | Успешный POST запрос (пользователь создан) |
| **204** | No Content | Успешный DELETE без тела ответа |
| **400** | Bad Request | Неверные параметры или тело запроса |
| **401** | Unauthorized | JWT отсутствует, невалиден или истек |
| **403** | Forbidden | Недостаточно прав (неверная роль) |
| **404** | Not Found | Ресурс не существует |
| **409** | Conflict | Конфликт (например, email уже существует) |
| **429** | Too Many Requests | Rate limit превышен |
| **500** | Internal Server Error | Ошибка сервера |
| **502** | Bad Gateway | Service недоступен |
| **503** | Service Unavailable | Сервис временно недоступен |

---

## Error Response Format

Все error responses следуют одному формату:

```json
{
  "error": "error_code",
  "error_description": "Human-readable description",
  "timestamp": "2026-02-23T10:00:00Z",
  "path": "/auth/google/callback",
  "status": 400
}
```

---

## JWT Token Structure

JWT состоит из 3 частей разделенных точками: `header.payload.signature`

**Пример декодирования в JavaScript:**
```javascript
const token = localStorage.getItem('access_token');
const parts = token.split('.');
const payload = JSON.parse(atob(parts[1]));
console.log(payload);
// Output:
// {
//   "sub": "user@gmail.com",
//   "email": "user@gmail.com",
//   "full_name": "John Doe",
//   "roles": ["EMPLOYEE"],
//   "iat": 1708686960,
//   "exp": 1708687860
// }
```

**Проверка в bash:**
```bash
token="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
echo $token | cut -d. -f2 | base64 -d | jq .
```

---

## CORS Configuration

API Gateway поддерживает CORS для следующих origins:
- https://voznjuk.net
- https://www.voznjuk.net
- http://localhost:3000 (разработка React)
- http://localhost:8080 (разработка)

**Allowed Methods:** GET, POST, PUT, DELETE, OPTIONS

**Allowed Headers:** Content-Type, Authorization, X-Requested-With

**JavaScript/React пример:**
```javascript
// CORS автоматически обрабатывается браузером
fetch('https://api.voznjuk.net/users/me', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  credentials: 'include'  // для cookies если нужны
});
```

---

## Rate Limiting

API Gateway применяет rate limiting:

| Endpoint | Limit | Window |
|----------|-------|--------|
| Обычные endpoints | 100 запросов | минута |
| `/auth/google/callback` | 10 попыток | 5 минут |
| `/auth/refresh` | 30 запросов | минута |
| `/users` (list) | 50 запросов | минута |

**Когда превышен лимит:**
```json
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
  "error": "rate_limit_exceeded",
  "error_description": "Too many requests",
  "retry_after": 60
}
```

**HTTP Header:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1708687860
```

---

## Postman Collection (для импорта)

Скопировать весь JSON ниже в Postman Import → Raw Text:

```json
{
  "info": {
    "name": "FA Portal Phase 1 API",
    "version": "1.0.0",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Auth Service",
      "item": [
        {
          "name": "Google Callback",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json",
                "type": "text"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"code\": \"4/0AY0e-g5Z...\",\n  \"state\": \"random_state\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/auth/google/callback",
              "host": ["{{base_url}}"],
              "path": ["auth", "google", "callback"]
            }
          }
        },
        {
          "name": "Refresh Token",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json",
                "type": "text"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"refresh_token\": \"{{refresh_token}}\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/auth/refresh",
              "host": ["{{base_url}}"],
              "path": ["auth", "refresh"]
            }
          }
        },
        {
          "name": "Logout",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{access_token}}",
                "type": "text"
              }
            ],
            "url": {
              "raw": "{{base_url}}/auth/logout",
              "host": ["{{base_url}}"],
              "path": ["auth", "logout"]
            }
          }
        }
      ]
    },
    {
      "name": "User Service",
      "item": [
        {
          "name": "Get Profile",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{access_token}}",
                "type": "text"
              }
            ],
            "url": {
              "raw": "{{base_url}}/users/{{user_email}}",
              "host": ["{{base_url}}"],
              "path": ["users", "{{user_email}}"]
            }
          }
        },
        {
          "name": "Assign Role (ADMIN only)",
          "request": {
            "method": "PUT",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{admin_token}}",
                "type": "text"
              },
              {
                "key": "Content-Type",
                "value": "application/json",
                "type": "text"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"role_name\": \"MANAGER\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/users/{{target_user_email}}/role",
              "host": ["{{base_url}}"],
              "path": ["users", "{{target_user_email}}", "role"]
            }
          }
        },
        {
          "name": "List Users (ADMIN only)",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{admin_token}}",
                "type": "text"
              }
            ],
            "url": {
              "raw": "{{base_url}}/users?page=0&size=20",
              "host": ["{{base_url}}"],
              "path": ["users"],
              "query": [
                {
                  "key": "page",
                  "value": "0"
                },
                {
                  "key": "size",
                  "value": "20"
                },
                {
                  "key": "role_filter",
                  "value": "MANAGER",
                  "disabled": true
                },
                {
                  "key": "is_active",
                  "value": "true",
                  "disabled": true
                }
              ]
            }
          }
        }
      ]
    },
    {
      "name": "Health Checks",
      "item": [
        {
          "name": "API Gateway Health",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/actuator/health",
              "host": ["{{base_url}}"],
              "path": ["actuator", "health"]
            }
          }
        },
        {
          "name": "Metrics",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/actuator/metrics",
              "host": ["{{base_url}}"],
              "path": ["actuator", "metrics"]
            }
          }
        }
      ]
    }
  ],
  "variable": [
    {
      "key": "base_url",
      "value": "http://localhost:8080",
      "type": "string"
    },
    {
      "key": "access_token",
      "value": "",
      "type": "string"
    },
    {
      "key": "refresh_token",
      "value": "",
      "type": "string"
    },
    {
      "key": "user_email",
      "value": "user@gmail.com",
      "type": "string"
    },
    {
      "key": "target_user_email",
      "value": "target@gmail.com",
      "type": "string"
    },
    {
      "key": "admin_token",
      "value": "",
      "type": "string"
    }
  ]
}
```

**Использование в Postman:**
1. Импортировать collection
2. Установить переменные (Environment):
   - `base_url`: http://localhost:8080 или https://api.voznjuk.net
   - `access_token`: получить из Google Callback
   - `refresh_token`: получить из Google Callback
   - `admin_token`: token от администратора
3. Запустить requests

---

## Интеграция с React Frontend

**Установить зависимости:**
```bash
npm install axios jwt-decode
```

**Создать API client:**
```javascript
// src/services/apiClient.js
import axios from 'axios';
import { jwtDecode } from 'jwt-decode';

const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:8080';

const apiClient = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Interceptor для добавления JWT в каждый запрос
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Interceptor для обновления token при 401
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;
    
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      
      try {
        const refreshToken = localStorage.getItem('refresh_token');
        const response = await axios.post(`${API_BASE_URL}/auth/refresh`, {
          refresh_token: refreshToken
        });
        
        localStorage.setItem('access_token', response.data.access_token);
        originalRequest.headers.Authorization = `Bearer ${response.data.access_token}`;
        
        return apiClient(originalRequest);
      } catch (refreshError) {
        localStorage.clear();
        window.location.href = '/login';
      }
    }
    
    return Promise.reject(error);
  }
);

export default apiClient;
```

**Использование в компонентах:**
```javascript
// src/pages/Profile.js
import { useEffect, useState } from 'react';
import apiClient from '../services/apiClient';

export default function Profile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    apiClient.get('/users/me')
      .then(res => setUser(res.data))
      .catch(err => console.error(err))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <div>Loading...</div>;

  return (
    <div>
      <h1>{user?.full_name}</h1>
      <p>{user?.email}</p>
      <p>Roles: {user?.roles?.join(', ')}</p>
    </div>
  );
}
```

---

**Дата:** 2026-02-23  
**API Version:** 1.0.0  
**Base URL:** https://api.voznjuk.net  
**Домен:** voznjuk.net

