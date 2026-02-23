# FA Portal Фаза 1 - Быстрый старт

Готовая реализация аутентификации через Google OAuth2 с микросервисной архитектурой на Spring Boot 3.1 и K8s.

## 🚀 Что было создано

### Документация (fa-documentation репозиторий)
- ✅ **ARCHITECTURE.md** - Полная архитектура системы с Mermaid диаграммами
- ✅ **DATABASE_SCHEMA.md** - Schema БД с примерами SQL запросов
- ✅ **SETUP_GUIDE.md** - Пошаговое руководство по настройке
- ✅ **API_REFERENCE.md** - Справочник всех REST endpoints
- ✅ **README.md** - Overview проекта

### Микросервисы
1. **fa-shared-lib** - Общая библиотека (JWT, DTOs, Security filters)
2. **fa-auth-service** (port 8081) - Google OAuth2 + JWT генерация
3. **fa-user-service** (port 8082) - Управление пользователями и ролями
4. **fa-api-gateway** (port 8080) - Spring Cloud Gateway с CORS

### Infrastructure
- **fa-infrastructure** - K8s manifests, docker-compose, SQL scripts

---

## ⚡ Быстрый старт (5 минут)

### Шаг 1: Подготовить локальные папки

**Вариант A: Использовать существующие локальные папки (РЕКОМЕНДУЕТСЯ)**
```bash
# Все папки уже созданы на C:\
cd C:\
ls fa-*   # Проверить что есть все 6 папок

# Или скопировать в рабочую директорию
mkdir ~/fa-portal-dev && cd ~/fa-portal-dev
cp -r C:\fa-* .
```

**Вариант B: Если выложили в GitHub** (позже)
```bash
mkdir ~/fa-portal-dev && cd ~/fa-portal-dev

git clone https://github.com/vozniukk/fa-documentation.git
git clone https://github.com/vozniukk/fa-shared-lib.git
git clone https://github.com/vozniukk/fa-auth-service.git
git clone https://github.com/vozniukk/fa-user-service.git
git clone https://github.com/vozniukk/fa-api-gateway.git
git clone https://github.com/vozniukk/fa-infrastructure.git
```

### Шаг 2: Настроить Google OAuth2

Следуй инструкциям в SETUP_GUIDE.md часть 1

```bash
# Сохранить credentials в переменные окружения
export GOOGLE_CLIENT_ID="xxxx.apps.googleusercontent.com"
export GOOGLE_CLIENT_SECRET="GOCSPX-xxxxx"
export JWT_SECRET="dev-secret-key-change-in-production"
```

### Шаг 3: Запустить PostgreSQL

```bash
cd fa-infrastructure
docker-compose -f docker-compose.local.yml up -d
psql -U who-fa-client -d who-fa-app -h localhost -f sql/schema.sql
```

### Шаг 4: Build и запустить сервисы

```bash
# fa-shared-lib
cd ../fa-shared-lib
gradle clean build publishToMavenLocal

# fa-auth-service (терминал 1)
cd ../fa-auth-service
gradle bootRun --args='--server.port=8081'

# fa-user-service (терминал 2)
cd ../fa-user-service
gradle bootRun --args='--server.port=8082'

# fa-api-gateway (терминал 3)
cd ../fa-api-gateway
gradle bootRun --args='--server.port=8080'
```

### Шаг 5: Протестировать

```bash
curl http://localhost:8080/actuator/health
```

---

## 📖 Документация

Полная документация в этой папке:

1. **ARCHITECTURE.md** - Начни отсюда!
2. **SETUP_GUIDE.md** - Инструкции по настройке
3. **DATABASE_SCHEMA.md** - Структура БД
4. **API_REFERENCE.md** - REST API endpoints

---

## 🔑 Ключевые компоненты

- ✅ Google OAuth2 (нет паролей)
- ✅ JWT токены (15min access, 7 дни refresh)
- ✅ 5 ролей (GUEST, EMPLOYEE, AUDITOR, MANAGER, ADMIN)
- ✅ Микросервисная архитектура
- ✅ PostgreSQL + JPA
- ✅ K8s готово

---

**Дата:** 2026-02-23  
**Status:** ✅ Ready for Phase 1 implementation

