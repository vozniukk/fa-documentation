# Фаза 1: Руководство по настройке и разработке

Пошаговое руководство для настройки Google OAuth2, локальной разработки и развертывания на K8s.

---

## Часть 0: Предварительные условия

### Системные требования

```bash
# 1. Java 21
java -version
# Expected: openjdk version "21.0.7" 2024-04-16

# 2. Gradle 8.6+
gradle -v
# Expected: Gradle 8.6 или выше

# 3. Docker & Docker Compose
docker --version
docker-compose --version
# Expected: Docker version 20.10+ и Docker Compose 2.0+

# 4. kubectl (для K8s)
kubectl version --client
# Expected: версия 1.26+

# 5. Git
git --version
# Expected: git version 2.30+

# 6. PostgreSQL client (psql) - опционально, для локальной работы
psql --version
# Expected: psql (PostgreSQL) 14+
```

### GitHub доступ

- Аккаунт GitHub (vozniukk)
- SSH ключи настроены (`ssh -T git@github.com`)
- Personal Access Token для GitHub Packages (если нужно публиковать)

---

## Часть 1: Настройка Google OAuth2

### Шаг 1: Создание Google Cloud Project

1. **Перейти в Google Cloud Console:**
   - https://console.cloud.google.com
   - Нажать "Select a Project" → "New Project"

2. **Создать новый project:**
   ```
   Project name: FA Portal (Фаза 1)
   Organization: voznjuk.net
   ```

3. **Ожидать создания (1-2 минуты)**

---

### Шаг 2: Включение OAuth2 Consent Screen

1. **В левом меню:** APIs & Services → OAuth consent screen

2. **Выбрать User Type: External** (потому что портал доступен всем)

3. **Заполнить информацию приложения:**
   ```
   App name: FA Portal
   User support email: admin@voznjuk.net
   App logo: [пропустить для сейчас]
   Authorized domains: voznjuk.net
   ```

4. **Scopes** (на вкладке "Scopes"):
   - Нажать "Add or Remove Scopes"
   - Добавить:
     - `https://www.googleapis.com/auth/userinfo.email`
     - `https://www.googleapis.com/auth/userinfo.profile`
   - Это минимум для получения email и профиля

5. **Test users** (на вкладке "Test users"):
   - Нажать "Add users"
   - Добавить emails для тестирования:
     ```
     admin@gmail.com
     dev@gmail.com
     ```

6. **Сохранить и продолжить**

---

### Шаг 3: Создание OAuth2 Credentials

1. **В левом меню:** APIs & Services → Credentials

2. **Создать новый credential:**
   - Нажать "Create Credentials" → "OAuth client ID"
   - Выбрать Application type: **Web application**

3. **Заполнить информацию:**
   ```
   Name: FA Portal Web Client
   Authorized JavaScript origins:
   - https://voznjuk.net
   - https://api.voznjuk.net
   - http://localhost:8080 (для локальной разработки)
   - http://localhost:3000 (для React dev server)
   
   Authorized redirect URIs:
   - https://api.voznjuk.net/auth/google/callback
   - https://api.voznjuk.net/login/oauth2/code/google (альтернативный путь)
   - http://localhost:8080/auth/google/callback (локальная разработка)
   - http://localhost:8080/login/oauth2/code/google
   ```

4. **Скопировать credentials:**
   ```
   Client ID: xxxx.apps.googleusercontent.com
   Client Secret: GOCSPX-xxxxx
   ```
   
   ⚠️ **ВАЖНО:** Никогда не коммитить CLIENT_SECRET в Git!

---

### Шаг 4: Сохранить credentials в безопасном месте

**Локально (для разработки):**

Создать файл `.env.local` (никогда не коммитить):
```bash
# .env.local (НЕ КОММИТИТЬ В GIT!)
GOOGLE_CLIENT_ID=xxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-xxxxx
JWT_SECRET=dev-secret-key-change-in-production
DB_USER=who-fa-client
DB_PASSWORD=password
DB_URL=jdbc:postgresql://localhost:5432/who-fa-app
```

**Для K8s (production):**

Credentials будут храниться в K8s Secret (см. Часть 3).

---

## Часть 2: Локальная разработка

### Шаг 1: Клонировать все репозитории

```bash
# Создать директорию для проекта
mkdir ~/fa-portal-dev
cd ~/fa-portal-dev

# Клонировать все репо
git clone https://github.com/vozniukk/fa-shared-lib.git
git clone https://github.com/vozniukk/fa-auth-service.git
git clone https://github.com/vozniukk/fa-user-service.git
git clone https://github.com/vozniukk/fa-api-gateway.git
git clone https://github.com/vozniukk/fa-infrastructure.git

# Проверить что все клонировалось
ls -la
# Expected: 5 директорий
```

---

### Шаг 2: Запустить PostgreSQL локально (Docker Compose)

```bash
cd fa-infrastructure

# Создать docker-compose.yml если его нет
cat > docker-compose.local.yml << 'EOF'
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: fa-postgres-local
    environment:
      POSTGRES_DB: who-fa-app
      POSTGRES_USER: who-fa-client
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U who-fa-client"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
EOF

# Запустить PostgreSQL
docker-compose -f docker-compose.local.yml up -d

# Проверить что запустился
docker ps | grep fa-postgres
docker-compose -f docker-compose.local.yml ps

# Логи (если есть проблемы)
docker-compose -f docker-compose.local.yml logs postgres
```

---

### Шаг 3: Создать SQL схему

```bash
# Переходим в директорию с SQL файлами
cd fa-infrastructure

# Проверить что schema.sql существует
ls -la sql/

# Если файла нет, скопировать из documentation
# Содержимое из DATABASE_SCHEMA.md (раздел "Полный setup script")

# Применить schema
psql -U who-fa-client -d who-fa-app -h localhost -f sql/schema.sql

# Проверить что таблицы созданы
psql -U who-fa-client -d who-fa-app -h localhost -c "\dt"
# Expected: вывод всех 5 таблиц (users, roles, user_roles, refresh_tokens, audit_log)
```

---

### Шаг 4: Настроить переменные окружения

**Для Windows PowerShell:**

```powershell
# Создать файл .env.ps1
$env:GOOGLE_CLIENT_ID="xxxx.apps.googleusercontent.com"
$env:GOOGLE_CLIENT_SECRET="GOCSPX-xxxxx"
$env:JWT_SECRET="dev-secret-key"
$env:SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/who-fa-app"
$env:SPRING_DATASOURCE_USERNAME="who-fa-client"
$env:SPRING_DATASOURCE_PASSWORD="password"

# Или создать batch файл set_env.bat
@echo off
set GOOGLE_CLIENT_ID=xxxx.apps.googleusercontent.com
set GOOGLE_CLIENT_SECRET=GOCSPX-xxxxx
set JWT_SECRET=dev-secret-key
set SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/who-fa-app
set SPRING_DATASOURCE_USERNAME=who-fa-client
set SPRING_DATASOURCE_PASSWORD=password
```

**Для macOS/Linux (.bash_profile или .zshrc):**

```bash
export GOOGLE_CLIENT_ID="xxxx.apps.googleusercontent.com"
export GOOGLE_CLIENT_SECRET="GOCSPX-xxxxx"
export JWT_SECRET="dev-secret-key"
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/who-fa-app"
export SPRING_DATASOURCE_USERNAME="who-fa-client"
export SPRING_DATASOURCE_PASSWORD="password"
```

---

### Шаг 5: Build и запуск fa-shared-lib

```bash
cd ~/fa-portal-dev/fa-shared-lib

# Build
gradle clean build

# Publish to local Maven repository
gradle publishToMavenLocal

# Проверить что опубликовалось
ls ~/.m2/repository/org/example/fa-shared-lib/
```

---

### Шаг 6: Build и запуск fa-auth-service

```bash
cd ~/fa-portal-dev/fa-auth-service

# Установить переменные окружения
# (используйте соответствующую команду для вашей ОС из Шага 4)

# Build
gradle clean build

# Запустить (порт 8081)
gradle bootRun --args='--server.port=8081'

# Expected вывод:
# ... Started AuthServiceApplication in X seconds
# Tomcat started on port(s): 8081

# Проверить в другом терминале
curl http://localhost:8081/actuator/health
# Expected: {"status":"UP"}
```

---

### Шаг 7: Build и запуск fa-user-service

```bash
cd ~/fa-portal-dev/fa-user-service

# Установить переменные окружения

# Build
gradle clean build

# Запустить (порт 8082)
gradle bootRun --args='--server.port=8082'

# Expected: Started UserServiceApplication in X seconds
# Tomcat started on port(s): 8082

# Проверить
curl http://localhost:8082/actuator/health
# Expected: {"status":"UP"}
```

---

### Шаг 8: Build и запуск fa-api-gateway

```bash
cd ~/fa-portal-dev/fa-api-gateway

# Установить переменные окружения

# Build
gradle clean build

# Запустить (порт 8080)
gradle bootRun --args='--server.port=8080'

# Expected: Started ApiGatewayApplication in X seconds
# Tomcat started on port(s): 8080

# Проверить
curl http://localhost:8080/actuator/health
# Expected: {"status":"UP"}
```

---

### Шаг 9: Протестировать весь flow локально

#### 9.1. Получить Google Authorization Code

В браузере открыть:
```
https://accounts.google.com/o/oauth2/v2/auth?client_id={CLIENT_ID}&redirect_uri=http://localhost:8080/auth/google/callback&response_type=code&scope=openid%20email%20profile&state=random_state
```

Замените `{CLIENT_ID}` на ваш реальный Client ID.

- Вы будете перенаправлены на форму входа Google
- Введите учетные данные (используйте один из test users)
- Разрешите доступ приложению
- Вы будете перенаправлены на:
  ```
  http://localhost:8080/auth/google/callback?code=4/0AY0e-g5Z...&state=random_state
  ```
- **Скопировать значение `code`**

#### 9.2. Обменять code на JWT

```bash
curl -X POST http://localhost:8080/auth/google/callback \
  -H "Content-Type: application/json" \
  -d '{
    "code": "4/0AY0e-g5Z...",
    "state": "random_state"
  }'

# Expected response:
# {
#   "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
#   "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
#   "token_type": "Bearer",
#   "expires_in": 900,
#   "user_email": "user@gmail.com"
# }
```

**Сохранить access_token:**
```bash
export ACCESS_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

#### 9.3. Получить профиль пользователя

```bash
curl http://localhost:8080/users/user@gmail.com \
  -H "Authorization: Bearer $ACCESS_TOKEN"

# Expected response:
# {
#   "email": "user@gmail.com",
#   "full_name": "User Name",
#   "roles": ["GUEST"],
#   "is_active": true,
#   "created_at": "2026-02-23T10:00:00Z"
# }
```

#### 9.4. Обновить токен (refresh)

```bash
curl -X POST http://localhost:8080/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }'

# Expected: новый access_token
```

#### 9.5. Logout

```bash
curl -X POST http://localhost:8080/auth/logout \
  -H "Authorization: Bearer $ACCESS_TOKEN"

# Expected: {"message":"Logged out successfully"}
```

---

## Часть 3: Развертывание на K8s (bravo.voznjuk.net)

### Предварительно

- Доступ к K8s кластеру на bravo.voznjuk.net
- kubectl настроен на кластер
- Право создавать namespace и secrets

---

### Шаг 1: Создать namespace и secrets

```bash
# 1. Создать namespace
kubectl create namespace who-fa-app

# 2. Создать Secret для Google OAuth2
kubectl create secret generic google-oauth-secret \
  --from-literal=CLIENT_ID=xxxx.apps.googleusercontent.com \
  --from-literal=CLIENT_SECRET=GOCSPX-xxxxx \
  -n who-fa-app

# 3. Создать Secret для JWT
kubectl create secret generic jwt-secret \
  --from-literal=JWT_SECRET=your-production-secret-key-min-32-chars \
  -n who-fa-app

# 4. Создать Secret для PostgreSQL (если еще не существует)
kubectl create secret generic postgres-secret \
  --from-literal=POSTGRES_USER=who-fa-client \
  --from-literal=POSTGRES_PASSWORD=your-db-password \
  -n who-fa-app

# Проверить что secrets созданы
kubectl get secrets -n who-fa-app
# Expected: google-oauth-secret, jwt-secret, postgres-secret
```

---

### Шаг 2: Создать SQL schema в PostgreSQL

```bash
# 1. Получить доступ к PostgreSQL pod (если он в кластере)
kubectl get pods -n who-fa-app -l app=postgres

# 2. Если Postgres это pod:
kubectl port-forward -n who-fa-app svc/postgres 5432:5432

# 3. В другом терминале применить schema
psql -U who-fa-client -d who-fa-app -h localhost -f fa-infrastructure/sql/schema.sql

# 4. Проверить
psql -U who-fa-client -d who-fa-app -h localhost -c "\dt"
```

---

### Шаг 3: Применить K8s manifests для сервисов

```bash
cd fa-infrastructure/k8s

# 1. Применить ConfigMaps (если есть)
kubectl apply -f configmaps/ -n who-fa-app

# 2. Применить Auth Service
kubectl apply -f deployments/auth-service.yaml -n who-fa-app

# 3. Применить User Service
kubectl apply -f deployments/user-service.yaml -n who-fa-app

# 4. Применить API Gateway
kubectl apply -f deployments/api-gateway.yaml -n who-fa-app

# 5. Применить Ingress
kubectl apply -f ingress/ingress.yaml -n who-fa-app

# Проверить статус
kubectl get pods -n who-fa-app
kubectl get svc -n who-fa-app
kubectl get ingress -n who-fa-app
```

---

### Шаг 4: Проверить deployment

```bash
# 1. Проверить pods запущены
kubectl get pods -n who-fa-app -w

# 2. Проверить логи (если есть ошибки)
kubectl logs -n who-fa-app deployment/fa-auth-service --tail=50
kubectl logs -n who-fa-app deployment/fa-user-service --tail=50
kubectl logs -n who-fa-app deployment/fa-api-gateway --tail=50

# 3. Проверить services
kubectl get svc -n who-fa-app

# 4. Проверить ingress
kubectl get ingress -n who-fa-app
kubectl describe ingress fa-ingress -n who-fa-app

# 5. Проверить endpoints
kubectl get endpoints -n who-fa-app
```

---

### Шаг 5: Проверить доступность

```bash
# 1. Через kubectl port-forward (для тестирования)
kubectl port-forward -n who-fa-app svc/api-gateway 8080:8080

# 2. В браузере или curl
curl http://localhost:8080/actuator/health

# 3. Проверить через Ingress (если DNS настроен)
curl https://api.voznjuk.net/actuator/health

# 4. Проверить сертификат (если HTTPS)
curl -v https://api.voznjuk.net/actuator/health
```

---

## Troubleshooting

### Проблема: "Connection refused" к PostgreSQL

**Решение:**
```bash
# 1. Проверить что Postgres pod running
kubectl get pods -n who-fa-app | grep postgres

# 2. Проверить network policy
kubectl get networkpolicies -n who-fa-app

# 3. Правильный service name в JDBC URL
# Должно быть: postgresql://postgres.who-fa-app.svc.cluster.local:5432/who-fa-app
# или localhost для локалки

# 4. Проверить credentials
kubectl get secret postgres-secret -n who-fa-app -o yaml
```

---

### Проблема: "401 Unauthorized" при доступе к /users

**Решение:**
```bash
# 1. Проверить JWT token
echo "eyJhbGc..." | jq -R 'split(".") | .[1] | @base64d'

# 2. Проверить что JWT_SECRET совпадает
kubectl get secret jwt-secret -n who-fa-app -o yaml

# 3. Проверить логи Gateway
kubectl logs -n who-fa-app deployment/fa-api-gateway | grep -i jwt

# 4. Проверить headers запроса
curl -v -H "Authorization: Bearer eyJhbGc..." http://localhost:8080/users/me
```

---

### Проблема: Google OAuth2 callback не работает

**Решение:**
```bash
# 1. Проверить что Redirect URI правильный в Google Cloud Console
# https://api.voznjuk.net/auth/google/callback

# 2. Проверить CORS на API Gateway
kubectl logs -n who-fa-app deployment/fa-api-gateway | grep -i cors

# 3. Проверить что auth-service получает CLIENT_ID и CLIENT_SECRET
kubectl get secret google-oauth-secret -n who-fa-app -o yaml

# 4. Тестировать локально сначала (http://localhost:8080)
```

---

### Проблема: "permission denied for schema public" при создании таблиц

**Решение:**

Выполнить SQL commands для привилегий:
```sql
-- Подключиться как postgres user
\c who-fa-app postgres

-- Выдать привилегии пользователю who-fa-client
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO "who-fa-client";
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO "who-fa-client";
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON FUNCTIONS TO "who-fa-client";

GRANT ALL PRIVILEGES ON SCHEMA public TO "who-fa-client";
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO "who-fa-client";
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO "who-fa-client";

-- Проверить
\dn+ public
```

---

### Проблема: Ingress не работает

**Решение:**
```bash
# 1. Проверить что Ingress Controller запущен
kubectl get pods -n ingress-nginx

# 2. Проверить Ingress конфиг
kubectl describe ingress fa-ingress -n who-fa-app

# 3. Проверить что Service существует
kubectl get svc -n who-fa-app api-gateway

# 4. Проверить DNS (если используется доменное имя)
nslookup api.voznjuk.net

# 5. Попробовать через port-forward сначала
kubectl port-forward -n who-fa-app svc/api-gateway 8080:8080
```

---

## Testing

### Локально с curl

```bash
# Сценарий 1: Полный flow
# 1. Получить code от Google (через браузер)
# 2. Обменять на JWT
curl -X POST http://localhost:8080/auth/google/callback \
  -H "Content-Type: application/json" \
  -d '{"code":"...","state":"..."}'
# 3. Сохранить access_token
# 4. Получить профиль
curl http://localhost:8080/users/me \
  -H "Authorization: Bearer $ACCESS_TOKEN"
# 5. Refresh token
curl -X POST http://localhost:8080/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token":"..."}'
# 6. Logout
curl -X POST http://localhost:8080/auth/logout \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

### С Postman

1. Импортировать collection: `fa-documentation/postman_collection.json`
2. Установить variables:
   - `{{base_url}}` = http://localhost:8080 (или https://api.voznjuk.net)
   - `{{google_client_id}}` = ваш Client ID
   - `{{google_client_secret}}` = ваш Client Secret
   - `{{access_token}}` = получено из callback
   - `{{refresh_token}}` = получено из callback
3. Запустить requests по порядку

---

## Next Steps (после успешного deploy)

- [ ] Настроить CI/CD pipeline в GitHub Actions
- [ ] Добавить мониторинг (Prometheus + Grafana - Фаза 6)
- [ ] Начать разработку Фазы 2 (Asset Management)
- [ ] Создать React фронтенд приложение (Фаза 5)

---

**Дата:** 2026-02-23  
**Домен:** voznjuk.net  
**K8s кластер:** bravo.voznjuk.net  
**Namespace:** who-fa-app

