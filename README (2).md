# URL Shortener at Scale

> A production-oriented URL shortening system built to learn and demonstrate how backend systems behave under real-world traffic, failures, caching, asynchronous processing, and horizontal scaling.

![System Design](./docs/system-design.png)

## 🚀 Overview

A URL shortener looks simple:

```text
Long URL → Short URL → Redirect
```

The interesting engineering problems begin when the system needs to serve a large number of requests reliably and with low latency.

This project focuses on the backend and system-design concepts behind a scalable URL shortener rather than treating it as a simple CRUD application.

### Goals

- Fast URL creation
- Low-latency redirects
- Efficient database usage
- Horizontal scalability
- Cache-first URL resolution
- Asynchronous analytics processing
- Rate limiting and abuse protection
- Failure handling and observability
- Containerized, production-oriented deployment

---

## 🏗️ Architecture

The system is organized around a fast synchronous request path and an asynchronous analytics path.

```text
                         ┌──────────────────────┐
                         │    Web / Mobile      │
                         │    / API Clients     │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │      DNS + CDN       │
                         │   Route 53/CloudFront │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │    Load Balancer     │
                         │     ALB / NGINX      │
                         └──────────┬───────────┘
                                    │
                         ┌──────────▼───────────┐
                         │      URL Service     │
                         │     Auto Scaled      │
                         └──────┬────────┬───────┘
                                │        │
                         ┌──────▼───┐ ┌─▼────────────┐
                         │   Redis  │ │   Database   │
                         │  Cache   │ │ URL Mappings │
                         └──────────┘ └──────────────┘
                                │
                                │ async event
                                ▼
                         ┌──────────────────────┐
                         │    Message Queue     │
                         └──────────┬───────────┘
                                    ▼
                         ┌──────────────────────┐
                         │   Worker / Consumer  │
                         └──────────┬───────────┘
                                    ▼
                         ┌──────────────────────┐
                         │     Analytics DB     │
                         └──────────────────────┘

             Monitoring / Logging / Tracing
                         └──► All services
```

> **Note:** The architecture diagram represents the production-oriented design. Use the technologies that are actually configured in your deployment.

---

# 🔄 Request Flows

## 1. Create Short URL

```text
Client
  │
  │ POST /api/shorten
  ▼
Load Balancer
  │
  ▼
URL Service
  │
  ├── Validate URL
  │
  ├── Generate unique short code
  │
  ├──────────────► Database
  │                 Store mapping
  │
  ├──────────────► Redis
  │                 Cache mapping
  │
  ▼
Return short URL
```

### Example

```http
POST /api/shorten
Content-Type: application/json

{
  "longUrl": "https://example.com/a/very/long/path"
}
```

Response:

```json
{
  "shortCode": "aB72x",
  "shortUrl": "https://short.example/aB72x"
}
```

The database remains the durable source of truth while Redis provides fast access to frequently requested mappings.

---

# ⚡ 2. Redirect Flow

Redirect traffic is the most latency-sensitive part of the system.

```text
Client
  │
  │ GET /aB72x
  ▼
Load Balancer
  │
  ▼
URL Service
  │
  ▼
Redis Cache
  │
  ├── Cache HIT ─────────────► Original URL
  │
  └── Cache MISS
          │
          ▼
       Database
          │
          ▼
      Store in Redis
          │
          ▼
     Original URL
          │
          ▼
      HTTP 301/302
          │
          ▼
      Destination
```

### Why Redis?

A redirect can happen much more frequently than URL creation.

Instead of querying the database for every redirect:

```text
Without cache:

Request → Service → Database → Response
```

the system aims for:

```text
With cache:

Request → Service → Redis → Response
```

This reduces database pressure and improves response latency for hot URLs.

---

# 📊 3. Asynchronous Analytics

Analytics should not unnecessarily slow down the redirect path.

```text
                    ┌───────────────┐
                    │ URL Service   │
                    └───────┬───────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
                 ▼                     ▼
          Fast Redirect          Click Event
                                      │
                                      ▼
                               Message Queue
                                      │
                                      ▼
                                   Worker
                                      │
                                      ▼
                                Analytics DB
```

A click event can contain information such as:

```json
{
  "shortCode": "aB72x",
  "timestamp": "2026-09-15T10:30:00Z",
  "referrer": "https://google.com",
  "userAgent": "...",
  "ip": "..."
}
```

The important design principle is:

> **Keep the critical path fast and move non-critical work to asynchronous processing.**

---

# 🧠 Key Engineering Concepts

## 1. Short Code Generation

The system needs a compact identifier that maps to the original URL.

Possible strategies include:

- Random Base62 strings
- Sequential IDs encoded with Base62
- Hash-based identifiers

The implementation should guarantee uniqueness and handle collisions safely.

---

## 2. Caching

Redis is used as a fast-access layer for URL mappings.

```text
shortCode → originalURL
```

Typical strategy:

```text
Read:
Redis → if miss → Database → Redis

Write:
Database → Redis
```

TTL can be used when cached entries should expire.

---

## 3. Database Indexing

The most common lookup is:

```text
Find URL by shortCode
```

Therefore, `shortCode` should have an appropriate index.

Without an index, database lookup can degrade as the dataset grows.

With an index:

```text
shortCode → indexed lookup → URL
```

---

## 4. Rate Limiting

A public URL shortener can be abused by:

- Excessive URL creation
- Automated requests
- Bots
- Brute-force endpoint access

Rate limiting can be applied per:

- IP
- User
- API key
- Endpoint

Redis can be used to maintain counters with expiration windows.

---

## 5. Horizontal Scaling

The URL service is designed to remain stateless wherever possible.

```text
                 Load Balancer
                /      |      \
               ▼       ▼       ▼
           Server 1 Server 2 Server 3
```

If traffic increases, additional instances can be added without changing the client-facing API.

---

## 6. Asynchronous Processing

Analytics and other non-critical operations can be moved away from the request path.

Benefits:

- Lower user-facing latency
- Better traffic absorption
- Independent worker scaling
- Retry capability
- Service decoupling

---

## 7. Health Checks

Services should expose health endpoints such as:

```http
GET /health
```

A health check can verify whether the application is able to serve traffic and whether required dependencies are available.

This allows a load balancer or orchestrator to avoid unhealthy instances.

---

## 8. Graceful Shutdown

When a server is terminated, it should:

1. Stop accepting new requests.
2. Finish in-flight requests.
3. Close database connections.
4. Stop consumers/workers safely.
5. Close Redis connections.
6. Exit cleanly.

This reduces dropped requests and inconsistent processing during deployments or scaling events.

---

# 🔐 Security Considerations

The system can include multiple layers of protection:

- Input validation
- Authentication
- Authorization
- Rate limiting
- HTTPS
- Secure headers
- WAF / firewall rules
- API abuse protection
- Secret management
- Audit logging

For a public deployment, additional URL abuse controls should be considered, including malicious-domain detection and abuse reporting.

---

# 📈 Observability

Production systems need more than application logs.

Useful signals include:

### Metrics

- Requests per second
- Redirect latency
- P95/P99 latency
- Cache hit ratio
- Error rate
- Database latency
- Queue depth
- Worker processing time

### Logs

Structured logs should make it possible to trace:

```text
Request ID
User ID
Short Code
Endpoint
Status Code
Latency
Error
```

### Health

```text
Application health
Database health
Redis health
Queue health
Worker health
```

---

# 🧪 Load Testing

The system should be tested under increasing traffic rather than assuming it will scale.

Example progression:

```text
1K requests
     ↓
10K requests
     ↓
100K requests
     ↓
1M+ requests
```

Measure:

- Throughput
- Latency
- Error rate
- CPU usage
- Memory usage
- Database load
- Redis performance
- Queue backlog

> Do not claim a specific throughput number unless it has been measured in your deployment.

---

# 🐳 Deployment

The application is designed to be container-friendly.

Typical deployment flow:

```text
Developer
   │
   ▼
Git Push
   │
   ▼
CI/CD
   │
   ├── Test
   ├── Build
   └── Docker Image
          │
          ▼
       Registry
          │
          ▼
   Kubernetes / ECS / VPS
          │
          ▼
   Auto-scaled Services
```

---

# 🛠️ Tech Stack

Update this section to match your actual implementation.

| Layer | Technology |
|---|---|
| Backend | Node.js / Express |
| Database | MongoDB / PostgreSQL |
| Cache | Redis |
| Queue | Kafka / RabbitMQ / SQS |
| Workers | Node.js |
| Containerization | Docker |
| Orchestration | Kubernetes / ECS |
| Reverse Proxy | NGINX |
| Testing | Jest / Supertest |
| Load Testing | k6 / Artillery |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus / Grafana |
| Cloud | AWS |

---

# 📁 Suggested Project Structure

```text
url-shortener/
│
├── src/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── workers/
│   ├── queues/
│   ├── config/
│   └── utils/
│
├── tests/
│
├── docs/
│   └── system-design.png
│
├── docker/
│
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── package.json
└── README.md
```

---

# 🔌 API

## Create Short URL

```http
POST /api/shorten
```

Request:

```json
{
  "longUrl": "https://example.com"
}
```

Response:

```json
{
  "shortCode": "aB72x",
  "shortUrl": "https://short.example/aB72x"
}
```

## Redirect

```http
GET /:shortCode
```

Response:

```http
HTTP/1.1 302 Found
Location: https://example.com
```

## Health Check

```http
GET /health
```

Response:

```json
{
  "status": "ok"
}
```

> Add or remove endpoints based on the APIs actually implemented in the repository.

---

# ⚙️ Local Development

## 1. Clone

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

## 2. Install dependencies

```bash
npm install
```

## 3. Configure environment variables

```bash
cp .env.example .env
```

Example:

```env
PORT=3000

DATABASE_URL=your_database_url

REDIS_URL=redis://localhost:6379

BASE_URL=http://localhost:3000
```

## 4. Start dependencies

If Docker Compose is configured:

```bash
docker compose up -d
```

## 5. Start the application

```bash
npm run dev
```

The API will be available at:

```text
http://localhost:3000
```

---

# 💡 Design Decisions

### Why Redis?

Redirects are read-heavy. Caching frequently accessed mappings reduces repeated database reads.

### Why asynchronous analytics?

Analytics are useful but shouldn't block the user's redirect response.

### Why stateless services?

Stateless application instances make horizontal scaling and replacement easier.

### Why database indexes?

The short-code lookup is a critical query path, so efficient indexed access is essential.

### Why rate limiting?

A public API must protect itself from excessive traffic and abuse.

---

# ⚠️ Failure Scenarios

A production-oriented design should consider dependency failures.

### Redis unavailable

Fallback to the database rather than making cached data a single point of failure.

```text
Redis failure
     ↓
Database fallback
     ↓
Continue serving requests
```

### Queue unavailable

The application should avoid blocking the primary redirect path indefinitely because analytics are unavailable.

### Database unavailable

The service should fail safely, expose useful health/metrics information, and avoid returning misleading success responses.

### Application instance unavailable

The load balancer should stop routing traffic to unhealthy instances.

---

# 📚 What I Learned

This project helped me move from thinking about:

```text
"How do I build an API?"
```

to thinking about:

```text
"How does this API behave under load?"
```

The main lessons were:

- Designing for read-heavy workloads
- Caching strategies
- Database indexing
- Stateless services
- Horizontal scaling
- Asynchronous processing
- Rate limiting
- Failure handling
- Observability
- Load testing
- Production deployment considerations

---

# 🚧 Future Improvements

Potential improvements include:

- Custom aliases
- URL expiration
- QR code generation
- Multi-region deployment
- Database sharding
- Read replicas
- Distributed rate limiting
- Advanced abuse detection
- Better analytics dashboards
- Distributed tracing
- Automated autoscaling
- Disaster recovery
- Infrastructure as Code

---

# 🎯 Project Philosophy

> **A simple idea. A complex, real-world system.**

This project is primarily a learning and engineering exercise focused on understanding backend scalability, system design, and production architecture.

The goal isn't to use every technology available.

The goal is to understand **why a technology is needed, what problem it solves, and what trade-off it introduces.**

---

## ⭐ If you found this useful

Feel free to explore the code, open an issue, or suggest improvements.

If you're also learning backend engineering and system design, I'd love to hear what you're building.

---

## 📄 License

Add your preferred license here, for example:

```text
MIT License
```
