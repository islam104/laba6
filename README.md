# HR Management System

Система управления подбором персонала для автоматизации процесса рекрутинга.

## Описание проекта

HR Management System - это веб-приложение на Java Spring Boot, которое автоматизирует процесс найма сотрудников. Система позволяет HR-менеджерам публиковать вакансии, кандидатам откликаться на них, планировать интервью и управлять офферами.

## Основные сущности

### Vacancy (Вакансия)
- **Поля**: title, description, location, salary, status, hrManager
- **Статусы**: ACTIVE, CLOSED, DRAFT
- **Описание**: Публикуется HR-менеджером для привлечения кандидатов

### Candidate (Кандидат)
- **Поля**: firstName, lastName, email, phone, experience, skills, resumeUrl
- **Описание**: Информация о соискателе, включая контактные данные и навыки

### Application (Заявка)
- **Поля**: vacancyId, candidateId, coverLetter, status
- **Статусы**: SUBMITTED, UNDER_REVIEW, INTERVIEW_SCHEDULED, INTERVIEW_COMPLETED, REJECTED, ACCEPTED, WITHDRAWN
- **Описание**: Связывает кандидата с вакансией, уникальная пара (candidate, vacancy)

### Interview (Интервью)
- **Поля**: applicationId, interviewer, scheduledTime, durationMinutes, status, type, notes
- **Статусы**: SCHEDULED, COMPLETED, CANCELLED, NO_SHOW
- **Типы**: TECHNICAL, HR, FINAL, PHONE
- **Описание**: Запланированное интервью с проверкой конфликтов времени для интервьюера

### Offer (Оффер)
- **Поля**: applicationId, candidateId, salary, startDate, offerExpirationDate, terms, status
- **Статусы**: PENDING, ACCEPTED, REJECTED, EXPIRED
- **Описание**: Предложение о работе, кандидат не может иметь более одного активного оффера

## Основные операции сервиса

### CRUD операции
- **Vacancy**: создание, чтение, обновление, удаление вакансий
- **Candidate**: создание, чтение, обновление, удаление кандидатов
- **Application**: создание, чтение, обновление, удаление заявок
- **Interview**: создание, чтение, обновление, удаление интервью
- **Offer**: создание, чтение, обновление, удаление офферов

### Бизнес-операции

1. **Подача заявки на вакансию**
   - Проверяет, что вакансия активна
   - Предотвращает дублирующие заявки
   - Автоматически устанавливает статус SUBMITTED

2. **Планирование интервью**
   - Проверяет конфликты времени для интервьюера
   - Обновляет статус заявки на INTERVIEW_SCHEDULED
   - Поддерживает различные типы интервью

3. **Создание оффера**
   - Проверяет, что кандидат прошел интервью
   - Гарантирует, что у кандидата нет других активных офферов
   - Устанавливает срок действия оффера (7 дней по умолчанию)

4. **Принятие оффера**
   - Автоматически отклоняет другие pending офферы кандидата
   - Обновляет статусы связанных сущностей
   - Проверяет срок действия оффера

5. **Получение статистики по вакансии**
   - Агрегирует данные по заявкам, интервью и офферам
   - Предоставляет полную аналитику по процессу найма

## Технологический стек

- **Java 25**
- **Spring Boot 4.0.2**
- **Spring Data JPA**
- **PostgreSQL**
- **Maven**
- **Lombok**
- **Jakarta Validation**

## Установка и запуск

### Предварительные требования
- Java 25+
- Maven 3.6+
- PostgreSQL 12+

### Настройка базы данных

1. Создайте базу данных PostgreSQL:
```sql
CREATE DATABASE hr_management_db;
```

2. Настройте переменные окружения в файле `.env`:
```bash
DB_USERNAME=postgres
DB_PASSWORD=your_password_here
DB_URL=jdbc:postgresql://localhost:5432/hr_management_db
```

### Запуск приложения

1. Клонируйте репозиторий
2. Настройте `.env` файл с параметрами подключения к БД
3. Запустите приложение:
```bash
mvn spring-boot:run
```

Приложение будет доступно по адресу: `http://localhost:8080`

## API документация

### Основные эндпоинты

- `GET /api/vacancies` - получить все вакансии
- `POST /api/vacancies` - создать вакансию
- `GET /api/candidates` - получить всех кандидатов
- `POST /api/candidates` - создать кандидата
- `GET /api/applications` - получить все заявки
- `POST /api/recruitment/apply` - подать заявку на вакансию
- `POST /api/recruitment/schedule-interview` - запланировать интервью
- `POST /api/recruitment/create-offer` - создать оффер
- `POST /api/recruitment/accept-offer/{id}` - принять оффер
- `GET /api/recruitment/vacancy/{id}/statistics` - получить статистику по вакансии

### Примеры запросов

Файл `requests.http` содержит полную коллекцию HTTP запросов для тестирования всех функций системы.

## Безопасность

- Подключен `Spring Security` с JWT (`access` + `refresh`)
- Пользователи хранятся в БД (`app_users`, `app_roles`, `app_user_roles`)
- Сессии refresh-токенов хранятся в `user_sessions`
- Хардкод пользователей в коде и SQL-скриптах не используется
- Доступ к endpoint'ам выдается по ролям: `ROLE_ADMIN`, `ROLE_HR`, `ROLE_INTERVIEWER`, `ROLE_CANDIDATE`

### Регистрация пользователя

- Endpoint: `POST /api/auth/register`
- Можно передать `roles` (массив ролей) и назначить любые роли, кроме `ROLE_ADMIN`
- Если `roles` не передан, по умолчанию назначается `ROLE_CANDIDATE`
- Проверка надежности пароля:
  - минимум 8 символов
  - минимум один спецсимвол

### JWT flow

1. `POST /auth/login` (или `/api/auth/login`) -> получить `accessToken` + `refreshToken`
2. Для защищенных endpoint'ов передавать `Authorization: Bearer <accessToken>`
3. `POST /auth/refresh` с refresh токеном -> получить новую пару токенов
4. Повторное использование старого refresh должно возвращать `401/403`

## TLS (HTTPS)

### 1. Генерация цепочки сертификатов (3 звена)

Скрипт создает цепочку `Root CA -> Intermediate CA -> Server`, и в каждом сертификате присутствует идентификатор студента:
- в `Subject` (`OU=Student-<ID>`)
- в SAN (`DNS=student-<ID>.demo4.local`)

```bash
chmod +x ./scripts/tls/generate-chain.sh
TLS_KEYSTORE_PASSWORD='strong-password' \
./scripts/tls/generate-chain.sh --student-id <STUDENT_ID> --out-dir ./.secrets/tls --domain localhost
```

Скрипт создает:
- `.secrets/tls/server-keystore.p12`
- root/intermediate/server сертификаты с уникальными именами (не как в примерах)

### 2. Запуск сервиса в TLS режиме

```bash
export TLS_KEYSTORE_PASSWORD='strong-password'
export TLS_KEYSTORE_PATH='./.secrets/tls/server-keystore.p12'
./mvnw spring-boot:run -Dspring-boot.run.profiles=tls
```

По умолчанию TLS профиль слушает порт `8443`.

### 3. Добавление сертификата в доверенные для браузера

Импортируйте root CA:
- файл: `.secrets/tls/atlas-root-<STUDENT_ID>.crt`

Примеры:
- macOS: Keychain Access -> System -> Certificates -> Import -> Always Trust
- Windows: `certmgr.msc` -> Trusted Root Certification Authorities -> Import
- Linux (Debian/Ubuntu): скопировать в `/usr/local/share/ca-certificates/` и выполнить `update-ca-certificates`

После импорта открывайте сервис через `https://localhost:8443`.

## CI/CD

В проект добавлены два пайплайна:
- GitHub Actions: `.github/workflows/ci.yml`
- GitLab CI: `.gitlab-ci.yml`

Оба пайплайна выполняют:
1. Компиляцию
2. Тестирование
3. Упаковку (`jar`)
4. Загрузку артефакта в хранилище артефактов CI

### Секреты (без утечек)

Не храните приватные ключи/keystore/пароли в репозитории.

Для GitHub:
- `TLS_KEYSTORE_B64` (base64 от `server-keystore.p12`)
- `TLS_KEYSTORE_PASSWORD`

Для GitLab:
- `TLS_KEYSTORE_B64` (Protected/Masked Variable)
- `TLS_KEYSTORE_PASSWORD` (Protected/Masked Variable)

## Тестовые данные

Приложение автоматически загружает тестовые данные при запуске через `data.sql`:
- 4 вакансии
- 5 кандидатов
- 5 заявок
- 2 запланированных интервью
- 1 оффер в статусе PENDING

## Особенности реализации

### Бизнес-правила
- Кандидат не может подать более одной заявки на одну вакансию
- Интервьюеры не могут иметь пересекающиеся по времени интервью
- Кандидат не может иметь более одного активного (PENDING) оффера одновременно
- При принятии оффера все другие pending офферы автоматически отклоняются

### Транзакции
Все бизнес-операции выполняются в транзакциях для обеспечения целостности данных. Операции, затрагивающие несколько сущностей (например, принятие оффера), атомарны.

### Валидация
Используется Jakarta Validation для валидации входных данных на уровне DTO.

## Лицензия

MIT License
