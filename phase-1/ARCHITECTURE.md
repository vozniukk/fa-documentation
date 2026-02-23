# Фаза 1: Архитектура аутентификации и управления пользователями

## Рассуждения и решения

### 1.1 Почему Google OAuth2?

Проанализировали несколько вариантов:

| Вариант | Плюсы | Минусы | Решение |
|---------|-------|--------|---------|
| **Google OAuth2** | Не храним пароли, высокая безопасность, простая интеграция, пользователи уже привыкли | Зависимость от Google, требует интернета | ✓ Выбран |
| **Keycloak** | Полный контроль, OIDC, мощный | Дополнительная инфраструктура, сложнее настройка | Миграция позже (Фаза 6) |
| **Собственный сервис** | Максимальный контроль | Много работы, security issues, требует maintenance | Не нужен с Google |
| **Azure AD / Okta** | Enterprise, мощный | Дорого, overkill для стартапа | Переоценить позже |

**Решение:** Google OAuth2 гарантирует безопасность (нет хранения паролей), простоту и низкие затраты на инфраструктуру. В будущем легко мигрировать на Keycloak если потребуется.

---

### 1.2 Почему JWT токены вместо Session?

Микросервисная архитектура требует **stateless аутентификации**. Сравнение:

| Подход | JWT | Session | Решение |
|--------|-----|--------|---------|
| **Масштабируемость** | ✓ Не требует серверного состояния | ✗ Нужно общее хранилище (Redis) | JWT лучше для микросервисов |
| **Распределенность** | ✓ Каждый сервис может валидировать | ✗ Зависит от центрального сервера | JWT независимый |
| **Безопасность** | ✓ Подписанный, не может быть подделан | ✓ Безопасен, но централизован | Равносильно |
| **Размер** | ✗ Больше размер (передается каждый запрос) | ✓ Только session ID | JWT немного больше |

**TTL конфигурация:**
- **Access token:** 15 минут (компромисс между безопасностью и UX)
- **Refresh token:** 7 дней (пользователь не логинится часто)
- **Логика:** При истечении access token → использовать refresh token для получения нового access token

**Преимущества JWT:**
- Каждый микросервис может валидировать JWT без запроса к auth-service
- Масштабируется горизонтально (можно запустить несколько инстансов)
- Не требует Redis или других хранилищ сессий

---

### 1.3 Почему email как Primary Key?

Анализ идентификаторов пользователя в Google OAuth2:

| ID тип | Email | Google ID (sub) | UUID |
|--------|-------|-----------------|------|
| **Стабильность** | ✓ Не меняется | ✓ Не меняется | ✓ Не меняется |
| **Уникальность** | ✓ Уникален в Google | ✓ Уникален в Google | ✓ Уникален |
| **Human-readable** | ✓ Да (user@gmail.com) | ✗ Нет (1234567890) | ✗ Нет (UUID) |
| **Использование** | ✓ Требуется для входа | ✗ Технический | ✗ Требует доп. хранения |
| **Индексирование** | ✓ Быстро по email | ✓ Быстро по google_id | ✓ Быстро |

**Выбор: Email как PRIMARY KEY**

Решение хранить оба:
- `email` (VARCHAR(255)) - **PRIMARY KEY** (естественный ключ)
- `google_id` (VARCHAR(255)) - **UNIQUE** (для быстрого поиска по Google ID)

Преимущества:
- Интуитивно понятно для разработчиков и администраторов
- Можно искать пользователя по email в логах и мониторинге
- Email известен с самого начала (от Google)
- Легко авторизоваться вручную (знаю email пользователя)

---

### 1.4 Почему role GUEST при первом логине?

**Стратегия:**
1. Пользователь входит первый раз → автоматически регистрируется с ролью **GUEST**
2. Администратор просматривает список пользователей
3. Администратор назначает реальную роль (EMPLOYEE, MANAGER, AUDITOR, ADMIN)

**Почему GUEST?**
- **Безопасность:** Неизвестный пользователь не имеет доступа к данным
- **Аудит:** Видно когда и кто впервые вошел в систему
- **Бизнес-логика:** Администратор контролирует кто получает доступ
- **Масштабируемость:** На стартапе администратор лично проверяет каждого

**Альтернативы:**
- Нет доступа до одобрения (усложнит UX)
- EMPLOYEE роль сразу (слишком много доступа)

---

## Архитектура системы

### Диаграмма потока аутентификации

```mermaid
sequenceDiagram
    participant User as Пользователь
    participant Browser as React Browser
    participant Google as Google OAuth2
    participant Gateway as API Gateway<br/>port 8080
    participant Auth as Auth-Service<br/>port 8081
    participant User_Svc as User-Service<br/>port 8082
    participant DB as PostgreSQL<br/>who-fa-app

    User->>Browser: Кликает "Войти через Google"
    Browser->>Google: Редирект на Google OAuth2
    Google->>Browser: Диалог авторизации
    User->>Google: Вводит credentials
    Google->>Browser: Успех! Редирект с code
    Browser->>Gateway: POST /auth/google/callback?code=...
    Gateway->>Auth: Маршрутизирует запрос
    Auth->>Google: Обменивает code на Google tokens
    Google-->>Auth: access_token (от Google)
    Auth->>Auth: Парсит Google token, получает email
    Auth->>User_Svc: POST /users (создать/обновить)
    User_Svc->>DB: INSERT/SELECT user
    User_Svc->>DB: SELECT user_roles
    User_Svc-->>Auth: User data с ролями
    Auth->>Auth: Генерирует JWT (claims: email, roles)
    Auth->>DB: INSERT refresh_token
    Auth-->>Browser: { access_token, refresh_token, expires_in }
    Browser->>Browser: Сохраняет в localStorage
    Browser->>Gateway: GET /api/users/me + Authorization: Bearer JWT
    Gateway->>Gateway: JWT validation filter
    Gateway->>User_Svc: GET /users/user@gmail.com
    User_Svc->>DB: Query user + roles
    User_Svc-->>Gateway: User response
    Gateway-->>Browser: User profile
    Browser->>Browser: Отображает профиль
```

---

### Диаграмма компонентов и взаимодействия

```mermaid
graph TB
    subgraph External["External Services"]
        GoogleOAuth["Google OAuth2 Provider<br/>accounts.google.com"]
    end

    subgraph Frontend["Frontend"]
        Browser["React Browser<br/>voznjuk.net<br/>localStorage: JWT tokens"]
    end

    subgraph K8s["K8s Namespace: who-fa-app"]
        subgraph Ingress_["Ingress & Load Balancing"]
            Ingress["nginx Ingress<br/>api.voznjuk.net:443"]
        end

        subgraph Services["Microservices"]
            Gateway["API Gateway<br/>port 8080<br/>Spring Cloud Gateway<br/>• JWT validation<br/>• CORS<br/>• Rate limiting<br/>• Маршрутизация"]
            Auth["Auth-Service<br/>port 8081<br/>• Google OAuth2 callback<br/>• JWT generation<br/>• Token refresh<br/>• Logout"]
            User["User-Service<br/>port 8082<br/>• CRUD пользователей<br/>• Управление ролями<br/>• Профиль"]
        end

        subgraph Shared["Shared Library"]
            SharedLib["fa-shared-lib<br/>• JwtTokenProvider<br/>• JwtAuthenticationFilter<br/>• DTOs<br/>• RoleEnum<br/>• SecurityConfig"]
        end

        subgraph Database["Data Storage"]
            DB["PostgreSQL<br/>who-fa-app database<br/>• users<br/>• roles<br/>• user_roles<br/>• refresh_tokens<br/>• audit_log"]
        end
    end

    Browser -->|HTTPS| Ingress
    Ingress -->|port 8080| Gateway
    Gateway -->|/auth/**| Auth
    Gateway -->|/users/**| User
    Gateway -->|JWT validation| SharedLib
    Auth -->|JWT generation| SharedLib
    User -->|JWT validation| SharedLib
    Auth -->|REST calls| User
    Auth -->|JDBC| DB
    User -->|JDBC| DB
    GoogleOAuth -->|oauth2-client| Auth
```

---

### Диаграмма ролей и привилегий

```mermaid
graph LR
    GUEST["👤 GUEST<br/>Роль по умолчанию<br/>• Просмотр своего профиля<br/>• Просмотр своей информации"]
    
    EMPLOYEE["👨‍💼 EMPLOYEE<br/>Сотрудник отдела<br/>• GUEST +<br/>• Просмотр активов<br/>• Просмотр отчетов<br/>(Фаза 2+)"]
    
    AUDITOR["🔍 AUDITOR<br/>Аудитор<br/>• EMPLOYEE +<br/>• Просмотр всех данных<br/>• Экспорт отчетов<br/>• Просмотр audit log"]
    
    MANAGER["📊 MANAGER<br/>Менеджер отдела<br/>• AUDITOR +<br/>• Создание активов<br/>• Редактирование активов<br/>• Управление сотрудниками<br/>• Перемещение активов"]
    
    ADMIN["🔐 ADMIN<br/>Администратор<br/>• Все полномочия<br/>• Управление ролями<br/>• Управление пользователями<br/>• System administration"]

    GUEST --> EMPLOYEE
    EMPLOYEE --> AUDITOR
    AUDITOR --> MANAGER
    MANAGER --> ADMIN

    style GUEST fill:#e1f5ff
    style EMPLOYEE fill:#c8e6c9
    style AUDITOR fill:#fff9c4
    style MANAGER fill:#ffe0b2
    style ADMIN fill:#ffccbc
```

---

### Таблица привилегий по ролям

| Действие | GUEST | EMPLOYEE | AUDITOR | MANAGER | ADMIN |
|----------|:-----:|:--------:|:-------:|:-------:|:-----:|
| **Профиль** |
| Просмотр своего профиля | ✓ | ✓ | ✓ | ✓ | ✓ |
| Редактирование своего профиля | ✓ | ✓ | ✓ | ✓ | ✓ |
| Просмотр других профилей | ✗ | ✗ | ✓ | ✓ | ✓ |
| **Активы (Фаза 2)** |
| Просмотр активов | ✗ | ✓ | ✓ | ✓ | ✓ |
| Создание активов | ✗ | ✗ | ✗ | ✓ | ✓ |
| Редактирование активов | ✗ | ✗ | ✗ | ✓ | ✓ |
| Удаление активов | ✗ | ✗ | ✗ | ✗ | ✓ |
| **Отчеты (Фаза 3)** |
| Просмотр отчетов | ✗ | ✗ | ✓ | ✓ | ✓ |
| Экспорт отчетов | ✗ | ✗ | ✓ | ✓ | ✓ |
| Создание отчетов | ✗ | ✗ | ✗ | ✓ | ✓ |
| **Управление** |
| Просмотр пользователей | ✗ | ✗ | ✓ | ✓ | ✓ |
| Управление сотрудниками | ✗ | ✗ | ✗ | ✓ | ✓ |
| Назначение ролей | ✗ | ✗ | ✗ | ✗ | ✓ |
| Удаление пользователей | ✗ | ✗ | ✗ | ✗ | ✓ |
| **Аудит** |
| Просмотр audit log | ✗ | ✗ | ✓ | ✓ | ✓ |
| Просмотр системных логов | ✗ | ✗ | ✗ | ✗ | ✓ |

---

## Deployment Topology

### K8s Кластер на bravo.voznjuk.net

```mermaid
graph TB
    subgraph Cluster["K8s Cluster: bravo.voznjuk.net"]
        subgraph Ingress_["Ingress Layer"]
            IngCtl["nginx Ingress Controller"]
        end

        subgraph NS["Namespace: who-fa-app"]
            subgraph Ing["Ingress"]
                Ing1["api.voznjuk.net/auth/** → auth-service:8081<br/>api.voznjuk.net/users/** → user-service:8082<br/>api.voznjuk.net/** → api-gateway:8080"]
            end

            subgraph GW["API Gateway Pod (replicas: 1)"]
                GW_Pod["fa-api-gateway:8080<br/>Spring Cloud Gateway<br/>• JWT validation<br/>• CORS<br/>• Rate limiting"]
            end

            subgraph AuthSvc["Auth-Service Pod (replicas: 1)"]
                Auth_Pod["fa-auth-service:8081<br/>Spring Boot<br/>• OAuth2 callbacks<br/>• JWT generation<br/>• Refresh tokens"]
            end

            subgraph UserSvc["User-Service Pod (replicas: 1)"]
                User_Pod["fa-user-service:8082<br/>Spring Boot + JPA<br/>• User CRUD<br/>• Role management<br/>• Profiles"]
            end

            subgraph DB_Pod["PostgreSQL Pod"]
                DB_C["PostgreSQL:16<br/>Port: 5432<br/>Database: who-fa-app<br/>User: who-fa-client"]
            end

            subgraph Config["Configuration"]
                Secrets["Secrets<br/>• google-oauth-secret<br/>• jwt-secret<br/>• postgres-secret"]
                ConfigMap["ConfigMaps<br/>• app-config<br/>• logging-config"]
            end

            subgraph Services["Service Discovery"]
                Svc_GW["Service: api-gateway<br/>Port: 8080"]
                Svc_Auth["Service: auth-service<br/>Port: 8081"]
                Svc_User["Service: user-service<br/>Port: 8082"]
                Svc_DB["Service: postgres<br/>Port: 5432"]
            end

            GW_Pod --> Svc_Auth
            GW_Pod --> Svc_User
            Auth_Pod --> Svc_DB
            User_Pod --> Svc_DB
            Auth_Pod --> Svc_User
            
            Ing1 --> Svc_GW
            Svc_GW --> GW_Pod
        end

        IngCtl --> Ing1
    end

    Internet["Internet"]
    Internet -->|HTTPS<br/>api.voznjuk.net| IngCtl
```

---

### Хранение конфиденциальной информации

```mermaid
graph LR
    subgraph Security["🔒 Security Management"]
        K8S_Secrets["K8s Secrets<br/>(who-fa-app namespace)<br/>• google-oauth-secret<br/>  └─ CLIENT_ID<br/>  └─ CLIENT_SECRET<br/>• jwt-secret<br/>  └─ JWT_SECRET<br/>• postgres-secret<br/>  └─ POSTGRES_USER<br/>  └─ POSTGRES_PASSWORD"]
        
        GithubSecrets["GitHub Secrets<br/>(для CI/CD)<br/>• GOOGLE_CLIENT_ID<br/>• GOOGLE_CLIENT_SECRET<br/>• JWT_SECRET<br/>• GHCR_TOKEN"]
    end

    GithubSecrets -->|GitHub Actions CI/CD| K8S_Secrets
    K8S_Secrets -->|Pod environment| Services["Services<br/>auth-service<br/>user-service<br/>api-gateway"]
    
    style Security fill:#ffebee
```

---

### Сетевая топология

```mermaid
graph TB
    subgraph Internet["Internet"]
        User["Пользователь<br/>voznjuk.net"]
        GoogleAPI["Google OAuth2"]
    end

    subgraph DNS["DNS (voznjuk.net)"]
        DNS1["api.voznjuk.net<br/>→ bravo.voznjuk.net"]
    end

    subgraph K8s["K8s Cluster: bravo.voznjuk.net"]
        Ingress["nginx Ingress<br/>port 443/80"]
        GW["api-gateway:8080<br/>(ClusterIP service)"]
        Auth["auth-service:8081<br/>(ClusterIP service)"]
        User["user-service:8082<br/>(ClusterIP service)"]
        DB["postgresql:5432<br/>(ClusterIP service)"]
    end

    User -->|HTTPS<br/>GET /auth/google| GoogleAPI
    User -->|HTTPS<br/>POST /auth/google/callback| DNS1
    DNS1 -->|Resolve| Ingress
    Ingress -->|Route /auth/**| Auth
    Ingress -->|Route /users/**| User
    Ingress -->|Route /**| GW
    Auth -->|HTTP| User
    Auth -->|TCP| DB
    User -->|TCP| DB
    GW -->|HTTP| Auth
    GW -->|HTTP| User
```

---

## Security Design

### 1. Где хранится CLIENT_SECRET?

```
🔴 НИКОГДА НЕ КОММИТИТЬ В GIT!

Хранилище: K8s Secret (who-fa-app namespace)
├── Имя Secret: google-oauth-secret
├── Ключи:
│   ├── CLIENT_ID: xxxx.apps.googleusercontent.com
│   └── CLIENT_SECRET: GOCSPX-xxxxx
├── Доступ: только pods в who-fa-app namespace
└── Шифрование: etcd at rest (K8s default)

Для CI/CD:
├── GitHub Secrets (во время сборки)
│   └── GOOGLE_CLIENT_SECRET
└── Передается в K8s Secret при deployment
```

**Команды для создания:**
```bash
kubectl create secret generic google-oauth-secret \
  --from-literal=CLIENT_ID=xxxx \
  --from-literal=CLIENT_SECRET=GOCSPX-xxxx \
  -n who-fa-app

kubectl get secrets -n who-fa-app
```

### 2. JWT Secret хранение

```
K8s Secret: jwt-secret
├── Ключ: JWT_SECRET
├── Используется в:
│   ├── auth-service (для генерации JWT)
│   ├── user-service (для валидации JWT)
│   └── api-gateway (для валидации JWT)
└── Rotation: Ежегодно или при компрометации
```

### 3. CORS конфигурация

```
Allowed Origins:
├── https://voznjuk.net
├── https://www.voznjuk.net
├── http://localhost:3000 (для локальной разработки React)
└── http://localhost:8080 (для локальной разработки backend)

Allowed Methods: GET, POST, PUT, DELETE, OPTIONS

Allowed Headers:
├── Content-Type
├── Authorization
└── X-Requested-With

Credentials: true (для cookies/auth headers)
```

### 4. Rate Limiting на API Gateway

```
├── По IP адресу:
│   └── 100 запросов / минута (для обычных endpoints)
│
├── Для auth/google/callback:
│   └── 10 попыток / 5 минут (защита от brute-force)
│
└── Для auth/refresh:
    └── 30 запросов / минута (защита от abuse)
```

### 5. Transport Security

```
✓ HTTPS only (TLS 1.2+)
✓ Certificates: Let's Encrypt (via cert-manager)
✓ HSTS headers включены
✓ Secure cookies (HttpOnly, Secure flags)
✓ No sensitive info in URLs (tokens в Authorization header)
```

---

## Технологический стек

| Компонент | Технология | Версия | Причина выбора |
|-----------|-----------|--------|----------------|
| **Язык** | Java | 21 | Производство, поддержка LTS |
| **Framework** | Spring Boot | 3.1.0 | Популярный, много библиотек |
| **Build system** | Gradle | 8.6 | Быстрее Maven, лучше для микросервисов |
| **OAuth2** | Spring Security OAuth2 | 6.0+ | Встроенная интеграция |
| **JWT** | io.jsonwebtoken (JJWT) | 0.11+ | Надежная библиотека |
| **API Gateway** | Spring Cloud Gateway | 4.0+ | Встроена в Spring, асинхронная |
| **БД** | PostgreSQL | 16 | Мощная, надежная, ACID |
| **ORM** | Hibernate + JPA | 6.2+ | Стандарт для Java |
| **REST** | Spring Web MVC | 3.1+ | Встроена в Spring Boot |
| **K8s** | Kubernetes | 1.26+ | Orchestration, scaling |
| **Container** | Docker | 20.10+ | Стандарт для microservices |
| **CI/CD** | GitHub Actions | - | Встроена в GitHub |

---

## Flow диаграмма разработки

```mermaid
graph LR
    A["1. Пользователь<br/>кликает Войти"] -->
    B["2. Редирект<br/>на Google"] -->
    C["3. Google<br/>авторизация"] -->
    D["4. Callback<br/>с code"] -->
    E["5. Auth Service<br/>обменивает code"] -->
    F["6. User Service<br/>регистрирует"] -->
    G["7. JWT<br/>генерируется"] -->
    H["8. Токены<br/>в localStorage"] -->
    I["9. Доступ<br/>к API"]
    
    style A fill:#e3f2fd
    style B fill:#e3f2fd
    style C fill:#fff9c4
    style D fill:#f3e5f5
    style E fill:#c8e6c9
    style F fill:#c8e6c9
    style G fill:#ffe0b2
    style H fill:#ffccbc
    style I fill:#81c784
```

---

## Система логирования и мониторинга

```mermaid
graph TB
    Auth["Auth-Service"]
    User["User-Service"]
    Gateway["API Gateway"]
    
    Auth -->|logs| ELK["ELK Stack<br/>(Фаза 6)"]
    User -->|logs| ELK
    Gateway -->|logs| ELK
    
    Auth -->|metrics| Prometheus["Prometheus<br/>(Фаза 6)"]
    User -->|metrics| Prometheus
    Gateway -->|metrics| Prometheus
    
    Prometheus -->|visualize| Grafana["Grafana<br/>(Фаза 6)"]
    
    style ELK fill:#ffe0b2
    style Prometheus fill:#ffe0b2
    style Grafana fill:#ffe0b2
```

---

## Миграция в будущем

### Фаза 6: Миграция на Keycloak (опционально)

Если потребуется более мощная система:
1. Установить Keycloak в K8s
2. Мигрировать пользователей (скрипт миграции БД)
3. Обновить auth-service для использования Keycloak
4. API остается без изменений (для frontend)

### Фаза 7: Social Login (Facebook, GitHub, и т.д.)

1. Добавить OAuth2 провайдеров в Google Cloud
2. Обновить ARCHITECTURE.md
3. Минимальные изменения в auth-service

---

## Next Steps

1. ✓ Создать fa-documentation с этим файлом
2. → Создать DATABASE_SCHEMA.md
3. → Создать SETUP_GUIDE.md
4. → Создать API_REFERENCE.md
5. → Создать fa-shared-lib репозиторий и код
6. → Создать fa-auth-service репозиторий и код
7. → Создать fa-user-service репозиторий и код
8. → Создать fa-api-gateway репозиторий и код

---

**Дата:** 2026-02-23  
**Версия:** 1.0.0  
**Автор:** GitHub Copilot  
**Домен:** voznjuk.net  
**K8s хост:** bravo.voznjuk.net

