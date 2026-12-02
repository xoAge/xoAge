## Привет! Я Андрей 👋
📫 Связаться: Telegram @Andrushamozet · email roxAg@inbox.ru

Java backend-разработчик, ищу работу..
Изучаю Spring-экосистему на практике.
 
### 🛠 Стек
 
- **Язык:** Java 21+
- **Фреймворки:** Spring Boot, Spring MVC, Spring Data JPA, Spring Kafka, Spring Cache, Spring Scheduler, Spring Validation, springdoc-openapi
- **Данные:** PostgreSQL, JDBC, Hibernate, Kafka, Caffeine, Redis, Jedis, Flyway, HikariCP
- **Надёжность:** retry с backoff и jitter, circuit breaker, rate limiting (fixed и sliding window, Lua), cache-aside, Transactional Outbox, идемпотентность
- **Тесты:** JUnit 5, Mockito, AssertJ, MockMvc, Testcontainers, Awaitility, MockRestServiceServer, WebMvcTest
- **Инструменты:** Maven, Git, Docker, Docker Compose, GitHub Actions, Swagger / OpenAPI, IntelliJ IDEA
 
### 🚀 Учебные проекты
 
| Проект | О чём | Ключевое |
|---|---|---|
| [**steam-tracker**](https://github.com/xoAge/steam-tracker) | Трекер онлайна и скидок Steam: сбор по расписанию, всплески по z-score, алерты в Telegram | Spring Scheduler, retry с jitter, circuit breaker, rate limiting на Redis (Lua), cache-aside, распределённая блокировка, z-score, Flyway, Testcontainers |
| [**coffee-shop**](https://github.com/xoAge/coffee-shop) | Микросервисы кофейни: заказы и бариста общаются через события | Kafka, Transactional Outbox, идемпотентные консьюмеры, DLT, database per service, eventual consistency, consumer group, Testcontainers, CI |
| [**library-spring**](https://github.com/xoAge/library-spring) | REST API библиотеки: путь от чистого JDBC до Spring Boot и JPA | Spring Data JPA, Flyway, решение N+1, пагинация, валидация, ProblemDetail, Swagger, тесты на трёх уровнях, Docker Compose, CI |
| [**currency-rates**](https://github.com/xoAge/currency-rates) | Курсы валют ЦБ РФ и конвертация между любыми валютами | RestClient с таймаутами, антикоррупционный слой, кеш Caffeine (защита от «давки»), BigDecimal, ProblemDetail, MockRestServiceServer, Docker, CI |
| [**redis-link-shortener**](https://github.com/xoAge/redis-link-shortener) | Консольный сервис сокращения ссылок на Redis: кеш поверх PostgreSQL, TTL, атомарные счётчики, rate limiting | Redis без Spring (Jedis), cache-aside поверх PostgreSQL, TTL, атомарные счётчики, rate limiting на Lua (fixed и sliding window), Testcontainers, CI |
| [**library**](https://github.com/xoAge/library) | Консольная домашняя библиотека на чистом JDBC - фундамент для library-spring | Чистый JDBC, DAO, HikariCP, Flyway, SQL без ORM. Предшественник library-spring |
 
В каждом репозитории есть README с описанием архитектуры и инструкцией запуска.

### 🗂 Прочее

| Проект | О чём | Ключевое |
|---|---|---|
| [**Sorting_Project**](https://github.com/xoAge/Sorting_Project) | Командный проект: консольная сортировка коллекции автомобилей | Работа в команде через Git, паттерны Strategy, Builder, Command, Stream API |
| [**IDEF3-Editor**](https://github.com/xoAge/IDEF3-Editor) | Десктопный редактор диаграмм IDEF3 | C#, .NET Framework 4.8, создание и управление блоками диаграммы по средствам интерфейса |

### 🎯 В планах
- Spring Security и JWT
- Метрики: Micrometer, Prometheus, Grafana
- Деплой сервисов

