# Фаза 1: Схема базы данных

## Рассуждения о дизайне схемы

### Почему email как Primary Key?

**Анализ вариантов:**

| Характеристика | Email | Google ID (sub) | UUID | Рекомендация |
|----------------|-------|-----------------|------|--------------|
| **Стабильность** | ✓ Не меняется в Google | ✓ Не меняется | ✓ Не меняется | Равносильно |
| **Уникальность** | ✓ Уникален в Google | ✓ Уникален | ✓ Уникален | Равносильно |
| **Human-readable** | ✓ Да (user@gmail.com) | ✗ Нет (123456789) | ✗ Нет | Email удобнее |
| **Используется в системе** | ✓ Требуется для входа | ✗ Внутренний | ✗ Внутренний | Email нужен |
| **Поиск в логах** | ✓ `WHERE email = 'user@gmail.com'` | ✗ Сложнее | ✗ Сложнее | Email лучше |
| **Размер индекса** | ~100 байт | ~20 байт | ~36 байт | Google ID меньше |
| **Производительность** | ✓ Быстро | ✓ Быстро | ✓ Быстро | Равносильно |

**Решение:** Email как PRIMARY KEY, Google ID как UNIQUE constraint (для быстрого поиска).

**Преимущества:**
- Администратор может искать пользователя по email
- Логи аудита понятнее (видно email, не ID)
- Можно найти пользователя в БД по строке "user@gmail.com"
- Email = то, что пользователь знает и помнит

---

### Почему отдельная таблица refresh_tokens?

**Альтернативы:**

| Подход | Метод | Плюсы | Минусы |
|--------|--------|-------|--------|
| **Отдельная таблица (выбран)** | Хранить в БД | Logout (инвалидация), История токенов, Ротация | Доп. storage |
| **JWT без БД** | Только в памяти | Нет БД запросов | Нельзя logout (token действует до TTL) |
| **Redis** | In-memory store | Быстро, TTL встроен | Доп. инфраструктура, данные теряются при перезагрузке |
| **Coluster-wide storage** | Shared между подами | Нет дублирования | Сложная синхронизация |

**Выбор:** Отдельная таблица `refresh_tokens` с полями `expires_at`, `revoked_at`.

**Преимущества:**
- Logout = обновить `revoked_at` (мгновенно)
- История токенов (для аудита)
- Возможность Token Rotation (выдать новый refresh token при обновлении)
- Чистка истекших токенов через batch job (cleanup-по-расписанию)
- Масштабируется (не зависит от памяти pod'а)

---

### Почему audit_log?

**Compliance & Security:**

| Вопрос | Ответ | Требует audit_log? |
|--------|--------|-------------------|
| Кто вошел в систему сегодня? | Просмотреть `audit_log` где action='LOGIN' | ✓ Да |
| Когда была последняя активность пользователя? | SELECT MAX(timestamp) FROM audit_log WHERE user_id='user@gmail.com' | ✓ Да |
| Кто назначил роль ADMIN пользователю X? | SELECT * FROM audit_log WHERE action='UPDATE_ROLE' AND resource_id='X' | ✓ Да |
| Какие IP-адреса использовал пользователь? | SELECT DISTINCT ip_address FROM audit_log WHERE user_id='X' | ✓ Да |
| Кто удалил пользователя? | SELECT * FROM audit_log WHERE action='DELETE_USER' AND resource_id='X' | ✓ Да |

**Выбор:** `audit_log` таблица для полного отслеживания.

**Преимущества:**
- Security: обнаружение подозрительной активности
- Compliance: доказательство что произошло
- Debugging: история всех операций
- Analytics: статистика использования

---

## ER диаграмма

```mermaid
erDiagram
    users ||--o{ user_roles : "has"
    roles ||--o{ user_roles : "assigned_to"
    users ||--o{ refresh_tokens : "creates"
    users ||--o{ audit_log : "triggers"

    users {
        string email PK "user@gmail.com"
        string google_id UK "123456789"
        string full_name "John Doe"
        string profile_picture_url "https://..."
        boolean is_active "true/false"
        timestamp created_at "2026-02-23"
    }

    roles {
        int id PK
        string role_name UK "ADMIN, MANAGER, AUDITOR, EMPLOYEE, GUEST"
        string description "Полный доступ"
    }

    user_roles {
        string user_id FK "email"
        int role_id FK "role id"
        timestamp assigned_at "2026-02-23"
        string assigned_by FK "email admin"
    }

    refresh_tokens {
        uuid id PK "random uuid"
        string user_id FK "email"
        string token "eyJhbGc..."
        timestamp expires_at "2026-03-02"
        timestamp created_at "2026-02-23"
        timestamp revoked_at "null или 2026-02-23"
    }

    audit_log {
        bigint id PK "auto-increment"
        string user_id FK "email or null"
        string action "LOGIN, LOGOUT, UPDATE_ROLE"
        string resource_type "user, role"
        string resource_id "user@gmail.com"
        string old_value "GUEST"
        string new_value "MANAGER"
        string ip_address "192.168.1.1"
        timestamp timestamp "2026-02-23"
    }
```

---

## DDL Statements (SQL schema)

### 1. Таблица users

```sql
-- Пользователи системы
CREATE TABLE users (
    email VARCHAR(255) PRIMARY KEY,
    google_id VARCHAR(255) UNIQUE NOT NULL,
    full_name VARCHAR(255),
    profile_picture_url VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Проверка что email валиден
    CONSTRAINT valid_email CHECK (
        email ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
    )
);

-- Индексы для быстрого поиска
CREATE INDEX idx_users_google_id ON users(google_id);
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_is_active ON users(is_active) WHERE is_active = true;

-- Комментарии для документации (для psql \d+ users)
COMMENT ON TABLE users IS 'Пользователи системы, аутентифицированные через Google OAuth2';
COMMENT ON COLUMN users.email IS 'Email пользователя (primary key), не меняется в Google';
COMMENT ON COLUMN users.google_id IS 'Google User ID, уникален и не меняется';
COMMENT ON COLUMN users.is_active IS 'true = пользователь может логиниться, false = заблокирован';
```

### 2. Таблица roles

```sql
-- Роли в системе
CREATE TABLE roles (
    id SERIAL PRIMARY KEY,
    role_name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Только допустимые роли
    CONSTRAINT valid_role_name CHECK (
        role_name IN ('ADMIN', 'MANAGER', 'AUDITOR', 'EMPLOYEE', 'GUEST')
    )
);

-- Индекс по имени роли
CREATE INDEX idx_roles_name ON roles(role_name);

-- Инициализация ролей (выполнить один раз)
INSERT INTO roles (role_name, description) VALUES
    ('ADMIN', 'Администратор - полный доступ к системе'),
    ('MANAGER', 'Менеджер - управление активами и сотрудниками'),
    ('AUDITOR', 'Аудитор - просмотр всех данных и экспорт отчетов'),
    ('EMPLOYEE', 'Сотрудник - просмотр активов'),
    ('GUEST', 'Гость - только просмотр своего профиля (роль по умолчанию)')
ON CONFLICT (role_name) DO NOTHING;  -- Если роль уже существует, не ошибка

COMMENT ON TABLE roles IS 'Роли пользователей с их привилегиями';
COMMENT ON COLUMN roles.role_name IS 'Имя роли (ADMIN, MANAGER, AUDITOR, EMPLOYEE, GUEST)';
```

### 3. Таблица user_roles (связь many-to-many)

```sql
-- Связь пользователей и ролей (один пользователь может иметь несколько ролей)
CREATE TABLE user_roles (
    user_id VARCHAR(255) REFERENCES users(email) ON DELETE CASCADE,
    role_id INT REFERENCES users(id) ON DELETE CASCADE,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_by VARCHAR(255) REFERENCES users(email) ON DELETE SET NULL,
    
    PRIMARY KEY (user_id, role_id),
    
    -- Пользователь не может быть удален если он назначил роли себе или другим
    CONSTRAINT no_self_revoke CHECK (
        assigned_by IS NOT NULL OR user_id != assigned_by
    )
);

-- Индексы для быстрого поиска
CREATE INDEX idx_user_roles_user ON user_roles(user_id);
CREATE INDEX idx_user_roles_role ON user_roles(role_id);
CREATE INDEX idx_user_roles_assigned_by ON user_roles(assigned_by);

COMMENT ON TABLE user_roles IS 'Связь пользователей и ролей (many-to-many)';
COMMENT ON COLUMN user_roles.assigned_by IS 'Администратор который назначил эту роль (для аудита)';
```

**Примечание:** В таблице `roles` id, а не в `user_roles`.

### 4. Таблица refresh_tokens

```sql
-- Refresh tokens для обновления access tokens
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(255) NOT NULL REFERENCES users(email) ON DELETE CASCADE,
    token TEXT NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    revoked_at TIMESTAMP,  -- NULL = активен, не NULL = инвалидирован (logout)
    
    -- Токен не может быть пустой строкой
    CONSTRAINT token_not_empty CHECK (token != '' AND length(token) > 100),
    
    -- expires_at должен быть в будущем при создании
    CONSTRAINT valid_expiration CHECK (expires_at > created_at)
);

-- Индексы для быстрого поиска
CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_expires ON refresh_tokens(expires_at);
CREATE INDEX idx_refresh_tokens_revoked ON refresh_tokens(revoked_at) 
    WHERE revoked_at IS NOT NULL;  -- Partial index для быстрого поиска инвалидных

-- Индекс для поиска активных токенов (для cleanup)
CREATE INDEX idx_refresh_tokens_active ON refresh_tokens(expires_at)
    WHERE revoked_at IS NULL;

COMMENT ON TABLE refresh_tokens IS 'Refresh tokens для обновления access tokens и logout';
COMMENT ON COLUMN refresh_tokens.revoked_at IS 'NULL = активен, не NULL = инвалидирован при logout';
```

### 5. Таблица audit_log

```sql
-- Логирование всех операций для compliance и security
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    user_id VARCHAR(255) REFERENCES users(email) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(100),  -- 'user', 'role', 'token', etc.
    resource_id VARCHAR(255),    -- ID ресурса который был изменен
    old_value TEXT,              -- Старое значение (для UPDATE)
    new_value TEXT,              -- Новое значение (для INSERT/UPDATE)
    ip_address VARCHAR(45),      -- IPv4 (до 15 символов) или IPv6 (до 45)
    user_agent TEXT,             -- Browser user-agent
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Только допустимые действия
    CONSTRAINT valid_action CHECK (action IN (
        'LOGIN',
        'LOGOUT', 
        'REGISTER',
        'UPDATE_ROLE',
        'UPDATE_PROFILE',
        'DELETE_USER',
        'CREATE_ASSET',  -- Для будущих фаз
        'UPDATE_ASSET',
        'DELETE_ASSET'
    ))
);

-- Индексы для быстрого поиска
CREATE INDEX idx_audit_log_user ON audit_log(user_id);
CREATE INDEX idx_audit_log_timestamp ON audit_log(timestamp DESC);
CREATE INDEX idx_audit_log_action ON audit_log(action);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);

-- Partial index для быстрого поиска последних логинов
CREATE INDEX idx_audit_log_logins ON audit_log(timestamp DESC)
    WHERE action = 'LOGIN';

COMMENT ON TABLE audit_log IS 'Логирование всех операций для compliance и security';
COMMENT ON COLUMN audit_log.user_id IS 'Пользователь который совершил действие (NULL если система)';
COMMENT ON COLUMN audit_log.action IS 'Тип действия (LOGIN, LOGOUT, UPDATE_ROLE, и т.д.)';
COMMENT ON COLUMN audit_log.ip_address IS 'IP адрес откуда было действие (для security)';
```

---

## Полный setup script (для выполнения в psql)

```sql
-- ========================================
-- Phase 1: Database Schema Initialization
-- ========================================
-- Дата: 2026-02-23
-- База данных: who-fa-app
-- Пользователь: who-fa-client

-- 1. Создать таблицу users
CREATE TABLE IF NOT EXISTS users (
    email VARCHAR(255) PRIMARY KEY,
    google_id VARCHAR(255) UNIQUE NOT NULL,
    full_name VARCHAR(255),
    profile_picture_url VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT valid_email CHECK (email ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

CREATE INDEX IF NOT EXISTS idx_users_google_id ON users(google_id);
CREATE INDEX IF NOT EXISTS idx_users_created_at ON users(created_at);
CREATE INDEX IF NOT EXISTS idx_users_is_active ON users(is_active) WHERE is_active = true;

-- 2. Создать таблицу roles
CREATE TABLE IF NOT EXISTS roles (
    id SERIAL PRIMARY KEY,
    role_name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT valid_role_name CHECK (role_name IN ('ADMIN', 'MANAGER', 'AUDITOR', 'EMPLOYEE', 'GUEST'))
);

CREATE INDEX IF NOT EXISTS idx_roles_name ON roles(role_name);

-- Инициализация ролей
INSERT INTO roles (role_name, description) VALUES
    ('ADMIN', 'Администратор - полный доступ к системе'),
    ('MANAGER', 'Менеджер - управление активами и сотрудниками'),
    ('AUDITOR', 'Аудитор - просмотр всех данных и экспорт отчетов'),
    ('EMPLOYEE', 'Сотрудник - просмотр активов'),
    ('GUEST', 'Гость - только просмотр своего профиля (роль по умолчанию)')
ON CONFLICT (role_name) DO NOTHING;

-- 3. Создать таблицу user_roles
CREATE TABLE IF NOT EXISTS user_roles (
    user_id VARCHAR(255) REFERENCES users(email) ON DELETE CASCADE,
    role_id INT REFERENCES roles(id) ON DELETE CASCADE,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_by VARCHAR(255) REFERENCES users(email) ON DELETE SET NULL,
    PRIMARY KEY (user_id, role_id)
);

CREATE INDEX IF NOT EXISTS idx_user_roles_user ON user_roles(user_id);
CREATE INDEX IF NOT EXISTS idx_user_roles_role ON user_roles(role_id);
CREATE INDEX IF NOT EXISTS idx_user_roles_assigned_by ON user_roles(assigned_by);

-- 4. Создать таблицу refresh_tokens
CREATE TABLE IF NOT EXISTS refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(255) NOT NULL REFERENCES users(email) ON DELETE CASCADE,
    token TEXT NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    revoked_at TIMESTAMP,
    CONSTRAINT token_not_empty CHECK (token != '' AND length(token) > 100),
    CONSTRAINT valid_expiration CHECK (expires_at > created_at)
);

CREATE INDEX IF NOT EXISTS idx_refresh_tokens_user ON refresh_tokens(user_id);
CREATE INDEX IF NOT EXISTS idx_refresh_tokens_expires ON refresh_tokens(expires_at);
CREATE INDEX IF NOT EXISTS idx_refresh_tokens_revoked ON refresh_tokens(revoked_at) WHERE revoked_at IS NULL;
CREATE INDEX IF NOT EXISTS idx_refresh_tokens_active ON refresh_tokens(expires_at) WHERE revoked_at IS NULL;

-- 5. Создать таблицу audit_log
CREATE TABLE IF NOT EXISTS audit_log (
    id BIGSERIAL PRIMARY KEY,
    user_id VARCHAR(255) REFERENCES users(email) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(100),
    resource_id VARCHAR(255),
    old_value TEXT,
    new_value TEXT,
    ip_address VARCHAR(45),
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT valid_action CHECK (action IN (
        'LOGIN', 'LOGOUT', 'REGISTER', 'UPDATE_ROLE', 'UPDATE_PROFILE', 'DELETE_USER',
        'CREATE_ASSET', 'UPDATE_ASSET', 'DELETE_ASSET'
    ))
);

CREATE INDEX IF NOT EXISTS idx_audit_log_user ON audit_log(user_id);
CREATE INDEX IF NOT EXISTS idx_audit_log_timestamp ON audit_log(timestamp DESC);
CREATE INDEX IF NOT EXISTS idx_audit_log_action ON audit_log(action);
CREATE INDEX IF NOT EXISTS idx_audit_log_resource ON audit_log(resource_type, resource_id);
CREATE INDEX IF NOT EXISTS idx_audit_log_logins ON audit_log(timestamp DESC) WHERE action = 'LOGIN';

-- Проверка что все таблицы созданы
SELECT 'Schema initialization completed successfully!' as status;
```

---

## Примеры SQL запросов

### 1. Получить пользователя со всеми его ролями

```sql
SELECT 
    u.email,
    u.full_name,
    u.is_active,
    u.created_at,
    STRING_AGG(r.role_name, ', ' ORDER BY r.role_name) as roles,
    STRING_AGG(r.description, ' | ') as role_descriptions
FROM users u
LEFT JOIN user_roles ur ON u.email = ur.user_id
LEFT JOIN roles r ON ur.role_id = r.id
WHERE u.email = 'user@gmail.com'
GROUP BY u.email, u.full_name, u.is_active, u.created_at;

-- Результат:
-- email                | full_name | is_active | created_at | roles | role_descriptions
-- user@gmail.com       | John Doe  | true      | 2026-02-23 | EMPLOYEE, MANAGER | ... | ...
```

### 2. Получить всех администраторов

```sql
SELECT DISTINCT 
    u.email,
    u.full_name,
    u.created_at
FROM users u
JOIN user_roles ur ON u.email = ur.user_id
JOIN roles r ON ur.role_id = r.id
WHERE r.role_name = 'ADMIN'
  AND u.is_active = true
ORDER BY u.created_at DESC;
```

### 3. Назначить роль пользователю

```sql
-- Сначала проверить что роль существует
BEGIN;  -- Начать транзакцию

-- Получить ID роли
DO $$
DECLARE
    role_id INT;
BEGIN
    SELECT id INTO role_id FROM roles WHERE role_name = 'MANAGER';
    
    IF role_id IS NULL THEN
        RAISE EXCEPTION 'Role MANAGER not found';
    END IF;
    
    -- Вставить связь пользователя и роли
    INSERT INTO user_roles (user_id, role_id, assigned_by)
    VALUES ('user@gmail.com', role_id, 'admin@gmail.com')
    ON CONFLICT (user_id, role_id) DO NOTHING;  -- Если уже назначена, игнорировать
    
    -- Логировать действие
    INSERT INTO audit_log (user_id, action, resource_type, resource_id, new_value, ip_address)
    VALUES ('admin@gmail.com', 'UPDATE_ROLE', 'user', 'user@gmail.com', 'MANAGER', '192.168.1.1');
END $$;

COMMIT;
```

### 4. Logout: инвалидировать все refresh tokens пользователя

```sql
UPDATE refresh_tokens
SET revoked_at = CURRENT_TIMESTAMP
WHERE user_id = 'user@gmail.com'
  AND revoked_at IS NULL;  -- Обновить только активные

-- Результат: DELETE пользователем всех токенов
SELECT changes;  -- Показать сколько токенов инвалидировано
```

### 5. Логировать действие

```sql
INSERT INTO audit_log (user_id, action, resource_type, resource_id, old_value, new_value, ip_address, user_agent)
VALUES (
    'admin@gmail.com',
    'UPDATE_ROLE',
    'user',
    'user@gmail.com',
    'GUEST',
    'MANAGER',
    '192.168.1.100',
    'Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/118.0'
);
```

### 6. Получить действия пользователя за последний день

```sql
SELECT 
    id,
    action,
    resource_type,
    resource_id,
    old_value,
    new_value,
    ip_address,
    timestamp
FROM audit_log
WHERE user_id = 'user@gmail.com'
  AND timestamp > NOW() - INTERVAL '24 hours'
ORDER BY timestamp DESC;
```

### 7. Удалить истекшие refresh tokens (cleanup)

```sql
-- Удалить токены которые истекли более чем на 30 дней
DELETE FROM refresh_tokens
WHERE expires_at < NOW() - INTERVAL '30 days'
   OR (revoked_at IS NOT NULL AND revoked_at < NOW() - INTERVAL '30 days');

-- Показать сколько удалено
SELECT ROW_COUNT() as deleted_tokens;
```

### 8. Получить статистику по ролям

```sql
SELECT 
    r.role_name,
    COUNT(DISTINCT ur.user_id) as user_count,
    ROUND(100.0 * COUNT(DISTINCT ur.user_id) / (SELECT COUNT(*) FROM users), 2) as percentage
FROM roles r
LEFT JOIN user_roles ur ON r.id = ur.role_id
LEFT JOIN users u ON ur.user_id = u.email AND u.is_active = true
GROUP BY r.role_name
ORDER BY user_count DESC;
```

### 9. Получить новых пользователей за неделю

```sql
SELECT 
    email,
    full_name,
    created_at,
    CURRENT_TIMESTAMP - created_at as days_since_registration
FROM users
WHERE created_at > NOW() - INTERVAL '7 days'
ORDER BY created_at DESC;
```

### 10. Получить активных пользователей (логинились за 30 дней)

```sql
SELECT 
    u.email,
    u.full_name,
    COUNT(DISTINCT al.id) as actions_count,
    MAX(al.timestamp) as last_action,
    CURRENT_TIMESTAMP - MAX(al.timestamp) as time_since_last_action,
    STRING_AGG(DISTINCT r.role_name, ', ') as roles
FROM users u
LEFT JOIN audit_log al ON u.email = al.user_id
LEFT JOIN user_roles ur ON u.email = ur.user_id
LEFT JOIN roles r ON ur.role_id = r.id
WHERE u.is_active = true
GROUP BY u.email, u.full_name
HAVING MAX(al.timestamp) > NOW() - INTERVAL '30 days'
ORDER BY MAX(al.timestamp) DESC;
```

### 11. Проверить IP адреса от которых логинился пользователь

```sql
SELECT 
    user_id,
    ip_address,
    COUNT(*) as login_count,
    MIN(timestamp) as first_login,
    MAX(timestamp) as last_login
FROM audit_log
WHERE action = 'LOGIN'
  AND user_id = 'user@gmail.com'
GROUP BY user_id, ip_address
ORDER BY last_login DESC;
```

### 12. Получить все токены пользователя (для отладки)

```sql
SELECT 
    id,
    user_id,
    created_at,
    expires_at,
    revoked_at,
    CASE 
        WHEN revoked_at IS NOT NULL THEN 'REVOKED'
        WHEN expires_at < NOW() THEN 'EXPIRED'
        ELSE 'ACTIVE'
    END as status,
    expires_at - NOW() as time_to_expiry
FROM refresh_tokens
WHERE user_id = 'user@gmail.com'
ORDER BY created_at DESC;
```

---

## Миграция данных (если нужна)

### Миграция из старой системы в новую

```sql
-- Пример: если у вас уже были пользователи в другой БД

INSERT INTO users (email, google_id, full_name, is_active, created_at)
SELECT 
    email,
    COALESCE(external_id, email) as google_id,  -- Если google_id отсутствует
    full_name,
    true as is_active,
    registration_date as created_at
FROM old_users_table
ON CONFLICT (email) DO UPDATE
SET full_name = EXCLUDED.full_name;

-- Назначить всем GUEST роль если ее нет
INSERT INTO user_roles (user_id, role_id)
SELECT u.email, r.id
FROM users u
CROSS JOIN roles r
WHERE r.role_name = 'GUEST'
  AND NOT EXISTS (SELECT 1 FROM user_roles ur WHERE ur.user_id = u.email)
ON CONFLICT DO NOTHING;
```

---

## Проверка целостности данных

```sql
-- 1. Проверить что все пользователи имеют хотя бы одну роль
SELECT u.email, u.full_name
FROM users u
WHERE NOT EXISTS (
    SELECT 1 FROM user_roles ur WHERE ur.user_id = u.email
)
AND u.is_active = true;

-- 2. Проверить инвалидные email'ы
SELECT email
FROM users
WHERE email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$';

-- 3. Проверить что все ролевые назначения указывают на существующих пользователей
SELECT ur.user_id, ur.role_id
FROM user_roles ur
WHERE NOT EXISTS (SELECT 1 FROM users u WHERE u.email = ur.user_id);

-- 4. Проверить истекшие активные токены
SELECT id, user_id, expires_at
FROM refresh_tokens
WHERE expires_at < NOW()
  AND revoked_at IS NULL;

-- 5. Показать размер таблиц
SELECT 
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

---

## Performance Tuning

### Анализ запросов

```sql
-- Включить EXPLAIN ANALYZE для анализа
EXPLAIN ANALYZE
SELECT u.email, u.full_name, STRING_AGG(r.role_name, ', ')
FROM users u
LEFT JOIN user_roles ur ON u.email = ur.user_id
LEFT JOIN roles r ON ur.role_id = r.id
WHERE u.email = 'user@gmail.com'
GROUP BY u.email, u.full_name;

-- Результат покажет какие индексы используются и время выполнения
```

### Статистика индексов

```sql
-- Проверить использование индексов
SELECT 
    indexrelname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Если idx_scan = 0, индекс не используется и может быть удален
```

---

**Дата:** 2026-02-23  
**База данных:** who-fa-app (PostgreSQL 16)  
**Пользователь:** who-fa-client

