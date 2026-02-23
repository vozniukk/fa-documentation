# Портал учета материальных средств (FA Portal)

Многоэтапный проект микросервисной архитектуры для малого предприятия.

## Структура проекта

Проект разделен на **7 фаз разработки**, каждая с собственной документацией и микросервисами.

### Фаза 1: Аутентификация и управление пользователями ✓ (текущая)
- Google OAuth2 интеграция
- JWT токены (access + refresh)
- Управление ролями и привилегиями
- **Документация:**
  - [ARCHITECTURE.md](phase-1/ARCHITECTURE.md) - архитектура системы
  - [SETUP_GUIDE.md](phase-1/SETUP_GUIDE.md) - руководство по настройке
  - [DATABASE_SCHEMA.md](phase-1/DATABASE_SCHEMA.md) - схема БД
  - [API_REFERENCE.md](phase-1/API_REFERENCE.md) - справочник API

### Фаза 2: Asset Management Core (планируется)
- Учет материальных средств
- Классификация активов
- Управление локациями

### Фаза 3: Business Logic & Accounting (планируется)
- Перемещение активов
- Амортизация
- Отчетность

### Фаза 4: Event-Driven Architecture (планируется)
- Kafka/RabbitMQ
- Event streaming между сервисами

### Фаза 5: Frontend (планируется)
- React приложение
- OAuth2 интеграция

### Фаза 6: Monitoring & DevOps (планируется)
- Prometheus + Grafana
- ELK Stack

### Фаза 7: Advanced Features (планируется)
- Документооборот
- Интеграция с внешними системами
- Мобильное приложение

## Микросервисы Фазы 1

| Сервис | Порт | Технология | Статус |
|--------|------|-----------|--------|
| fa-shared-lib | - | Java 21 + Gradle | Разработка |
| fa-auth-service | 8081 | Spring Boot + OAuth2 | Разработка |
| fa-user-service | 8082 | Spring Boot + JPA | Разработка |
| fa-api-gateway | 8080 | Spring Cloud Gateway | Разработка |
| fa-infrastructure | - | K8s + Helm | Разработка |

## Инфраструктура

- **K8s кластер:** bravo.voznjuk.net
- **Namespace:** who-fa-app
- **Домен:** voznjuk.net
- **API Gateway:** api.voznjuk.net
- **PostgreSQL:** who-fa-app база данных

## Быстрый старт

### Локальная разработка
```bash
# Клонировать все репозитории
git clone https://github.com/vozniukk/fa-shared-lib.git
git clone https://github.com/vozniukk/fa-auth-service.git
git clone https://github.com/vozniukk/fa-user-service.git
git clone https://github.com/vozniukk/fa-api-gateway.git
git clone https://github.com/vozniukk/fa-infrastructure.git

# Подробная инструкция в SETUP_GUIDE.md
```

### Развертывание на K8s
```bash
cd fa-infrastructure
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/secrets/
kubectl apply -f k8s/services/
kubectl apply -f k8s/ingress/
```

## Документация по фазам

- **Фаза 1**: см. папку `phase-1/`
- **Фаза 2**: см. папку `phase-2/` (будет добавлена)
- ... и т.д.

## Контакты и вопросы

Для вопросов по архитектуре или разработке, см. соответствующие документы в папке фазы.

---

**Дата обновления:** 2026-02-23
**Java версия:** 21
**Gradle версия:** 8.6
**Spring Boot версия:** 3.1.0

