# URL Shortener at Scale — Spring Boot + Redis

> **For recruiters:** A backend-systems project showing cache-first design, rate limiting, async analytics, and testing — the patterns behind high-traffic redirect services.

**Problem:** A naive shortener hits the database on every redirect and blocks on analytics, so it slows down exactly when traffic spikes.
**What I built:** Base62 short codes with collision handling, Redis cache-first redirects with PostgreSQL fallback, distributed per-IP rate limiting, asynchronous click analytics, health checks/metrics, Docker Compose setup, and JUnit tests. Design notes in `DESIGN.md`, testing notes in `TESTING.md`.
**Stack:** Java 17 · Spring Boot 3 · PostgreSQL · Redis · Docker · JUnit 5
**Run it:** `docker-compose up -d`, then create a link via `POST http://localhost:8080/api/v1/urls/shorten` — see *API* below.
**Author:** Ansh Jaiswal — Software Developer Intern @ AetherNova, B.Tech CSE 2027, LPU · [LinkedIn](https://www.linkedin.com/in/anshjais)

---
> A production-oriented URL shortener built with Spring Boot, PostgreSQL, Redis, rate limiting, and asynchronous analytics.

This project demonstrates how a simple URL shortener can remain fast and reliable under real-world traffic. The main design goals are cache-first redirects, efficient database access, horizontal scalability, and graceful dependency failures.

## Architecture

The redirect path is kept fast and analytics work is handled asynchronously.

```
Client
  |
  v
Load Balancer --> Spring Boot URL Service
                         |          |
                         v          v
                      Redis     PostgreSQL
                    (cache,       (durable
                   rate limits)   mappings)
                         |
                         v
                 Async analytics events
```

### Request flow

**Create:** validate the URL, generate a unique Base62 short code, store the mapping in PostgreSQL, and cache it in Redis.

**Redirect:** check Redis first, fall back to PostgreSQL on a cache miss, refresh the cache, and return an HTTP 302 redirect. Click counters and analytics do not block the redirect response.

## Features

- Base62 short-code generation with collision handling
- Redis cache-first URL resolution
- PostgreSQL persistence for URL mappings and analytics
- Distributed per-IP rate limiting with Redis
- Asynchronous click analytics and counter synchronization
- Validation, error responses, health checks, and metrics
- Docker Compose setup for local PostgreSQL, Redis, and the application
- Stateless application design suitable for horizontal scaling

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3 |
| Database | PostgreSQL 14+ with Spring Data JPA |
| Cache and rate limiting | Redis 7+ |
| Deployment | Docker and Docker Compose |
| Testing | JUnit 5, Spring Boot Test |

## API

### Create a short URL

```http
POST /api/v1/urls/shorten
Content-Type: application/json
```

```json
{
  "longUrl": "https://example.com/very/long/path"
}
```

Returns `201 Created` with the generated short code and URL. Invalid input returns `400`, and requests over the limit return `429`.

### Redirect

```http
GET /{shortCode}
```

Returns `302 Found` with a `Location` header. Missing or expired links return `404` or `410`.

### Health and metrics

```http
GET /actuator/health
GET /actuator/prometheus
```

## Local Development

### Prerequisites

- Java 17+
- Maven 3.8+
- Docker and Docker Compose

### Start the application

```bash
docker-compose up -d
```

The application is available at `http://localhost:8080`. The Compose file starts PostgreSQL, Redis, and the Spring Boot service.

To run the application directly after starting the dependencies:

```bash
mvn spring-boot:run
```

Test URL creation:

```bash
curl -X POST http://localhost:8080/api/v1/urls/shorten \
  -H "Content-Type: application/json" \
  -d '{"longUrl":"https://example.com"}'
```

Run tests with:

```bash
mvn test
```

## Resilience and Scaling

- Redis failures fall back to PostgreSQL for URL resolution where possible.
- Database failures return an appropriate service error instead of a false success.
- Analytics are non-blocking, so queue or publisher failures do not slow redirects.
- Stateless instances can run behind a load balancer and share Redis and PostgreSQL.
- The `shortCode` lookup is indexed for efficient reads as data grows.

## Project Structure

```text
src/main/java/com/shortener/
  controller/   HTTP endpoints
  service/      URL, redirect, rate-limit, and analytics logic
  repository/   PostgreSQL access
  entity/       URL and analytics entities
  config/       Redis and scheduling configuration
  util/         Base62 encoding
```

See [DESIGN.md](DESIGN.md), [TESTING.md](TESTING.md), and [src/main/resources/redis-keys.md](src/main/resources/redis-keys.md) for more detail.

## Project Philosophy

The goal is not to add every possible technology. It is to understand why each part is needed, what problem it solves, and which trade-offs it introduces when a simple URL shortener becomes a real backend system.
