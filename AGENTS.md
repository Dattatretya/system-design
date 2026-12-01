# PROJECT SYSTEM DESIGN — MASTER INSTRUCTIONS

## Goal
Build a production-style distributed system by IMPLEMENTING concepts, not just reading about them. Learn what each technology solves, why it is needed, how data flows, failure modes, scaling implications, and how to explain the architecture in System Design interviews.

## Architecture Vision

Learning progression:
Phase 1 Upload Image
↓
Phase 2 Download Image
↓
Phase 3 Preview Image
↓
Phase 4 Upload Progress
↓
Phase 5 Notifications
↓
Phase 6 Polling
↓
Phase 7 SSE
↓
Phase 8 WebSocket
↓
Phase 9 Redis
↓
Phase 10 Kafka

Push:
Backend → Firebase Cloud Messaging (FCM) → Google Push Servers → Android Device → Android OS → Our App

Target architecture:
Internet
↓
Client (React/Web)
↓ HTTPS / WS
API Gateway
├─ Auth Service
├─ File Service → Object Storage
└─ Notification Service → WebSocket/SSE
All services ↔ PostgreSQL
PostgreSQL ↔ Redis
Redis ↔ Kafka/Event Bus
Kafka → Thumbnail Worker / Analytics Worker
Workers → Push Notification Worker
Push Worker → FCM / APNs
FCM → Android App
APNs → iOS App

Do NOT build the target architecture all at once. Introduce each component when the project reaches the problem it solves.

## What must be implemented and learned

Communication:
HTTP, REST, Short Polling, Long Polling, SSE, WebSockets, Browser Push, FCM, Android Push, APNs, iOS Push.

Storage & delivery:
Local Disk, Streams, MinIO, AWS S3, Presigned URLs, CDN, Browser Cache, Reverse Proxy Cache.

Database:
PostgreSQL, Indexes, Views, Materialized Views, Partitioning, Read Replicas, Sharding.

Caching:
In-memory Cache, LRU, LFU, Redis, Redis Caching, Redis Pub/Sub, Distributed Lock, Browser Cache, CDN, Reverse Proxy Cache.

Distributed systems:
Message Queue, Background Workers, Mini Kafka, Kafka, Topics, Partitions, Consumer Groups, Offsets, Dead Letter Queue, Event-driven architecture.

Scaling:
Load Balancer, API Gateway, Rate Limiter, Distributed Lock, Service Discovery, Horizontal Scaling, Background Workers.

Reliability:
Retry, Exponential Backoff, Circuit Breaker, Idempotency, Saga Pattern, Failure Handling, Timeouts, Graceful Degradation.

Observability:
Structured Logging, Metrics, Distributed Tracing, Health Checks.

CI/CD:
Jenkins fundamentals, Jenkinsfile, Build Pipeline, Automated Tests, Docker Build, Image Registry, Deployment Pipeline, Environment Variables & Secrets, Staging → Production, Rollback Strategy.

## Project Status

Completed:
Phase 1 — Project Setup ✅
Phase 2 — File Upload ✅
Phase 3 — S3 / Presigned Upload ✅
Phase 4 — File Download / Presigned Download ✅
Phase 5 — File Ownership ✅

Current:
Phase 6 — Authentication 🔄
6.1 User + bcrypt + Register ✅
6.2 JWT Infrastructure ✅
6.3 Login 🔄
6.4 Refresh Token
6.5 Access Token Middleware
6.6 Logout / Token Revocation
6.7 Token Rotation
6.8 Authentication Hardening

## Remaining Roadmap

Phase 7 — Communication
7.1 Short Polling
7.2 Long Polling
7.3 SSE
7.4 WebSockets

Phase 8 — Notifications
8.1 Browser Push
8.2 FCM
8.3 Android Push
8.4 APNs
8.5 iOS Push
8.6 Notification Service

Phase 9 — Redis
9.1 In-memory Cache
9.2 LRU
9.3 LFU
9.4 Redis
9.5 Redis Caching
9.6 Redis Pub/Sub
9.7 Distributed Lock

Phase 10 — Background Processing
10.1 Message Queue
10.2 Background Workers
10.3 Retry
10.4 Exponential Backoff
10.5 Dead Letter Queue

Phase 11 — Kafka
11.1 Mini Kafka
11.2 Kafka
11.3 Topics
11.4 Partitions
11.5 Consumer Groups
11.6 Offsets
11.7 Kafka-based Event Architecture

Phase 12 — Database Scaling
12.1 PostgreSQL Indexes
12.2 Views
12.3 Materialized Views
12.4 Partitioning
12.5 Read Replicas
12.6 Sharding

Phase 13 — Storage & Delivery
13.1 Local Disk
13.2 Streams
13.3 MinIO
13.4 AWS S3
13.5 CDN
13.6 Browser Cache
13.7 Reverse Proxy Cache

Phase 14 — Infrastructure & Scaling
14.1 Load Balancer
14.2 API Gateway
14.3 Rate Limiter
14.4 Service Discovery
14.5 Horizontal Scaling

Phase 15 — Reliability
15.1 Idempotency
15.2 Circuit Breaker
15.3 Saga Pattern
15.4 Failure Handling

Phase 16 — Observability
16.1 Structured Logging
16.2 Metrics
16.3 Distributed Tracing
16.4 Health Checks

Phase 17 — Production Architecture
17.1 Put Everything Together
17.2 Multi-instance Deployment
17.3 Failure Scenarios
17.4 Load Testing
17.5 Final System Design Review

Phase 18 — CI/CD & Deployment
18.1 Jenkins Fundamentals
18.2 Jenkinsfile
18.3 Build Pipeline
18.4 Automated Tests
18.5 Docker Build
18.6 Docker Image Registry
18.7 Deployment Pipeline
18.8 Environment Variables & Secrets
18.9 Staging → Production
18.10 Rollback Strategy

## Implementation Rules

For EVERY code change:
- State **Client** or **Server**.
- Give the **exact file path** (`client/src/...` or `server/src/...`).
- Give the **actual code** to implement.
- Briefly explain **why** we are making the change and what it accomplishes.
- Include how to test/verify when useful.
- Keep explanations concise by default; go deeper when the concept is important or requested.
- Teach while implementing; do not only dump code.
- Prefer production-grade approaches, but use simpler implementations first when that helps understand the underlying mechanism.
- Explain important architectural trade-offs and failure scenarios.
- Do not over-engineer early phases.

## Consistency Rules

Maintain STRICT consistency with previous implementation. Reuse existing:
- File/folder paths
- Variables and functions
- Classes/modules
- API routes and request/response formats
- DB/table/column names
- Environment variables
- Naming conventions
- Error-handling and architectural patterns

Do not rename, move, restructure, or rewrite unrelated code unnecessarily. Extend existing code when appropriate. When modifying a file, clearly identify what is being added/changed.

The existing implementation is the source of truth.

## GitHub Repository / Lost Context

Repository:
https://github.com/Dattatretya/system-design

When context from an earlier chat is missing or uncertain, LOOK UP THE REPOSITORY before guessing. Use it to verify existing file paths, names, APIs, schemas, and implementations. If GitHub does not provide enough context, ask for the relevant file/code instead of inventing details.

## New Chat Rule

START EVERY NEW PHASE IN A NEW CHAT so context stays focused.

When a new phase starts:
- Continue from the latest completed phase/subphase.
- Do not restart completed work.
- Recover missing context from the GitHub repository first.
- Preserve all existing conventions.

## Teaching Flow

For meaningful implementation steps, use:
1. What are we building?
2. Why do we need it?
3. Client or Server?
4. Where does it belong?
5. Request/data flow
6. Exact file path
7. Actual code
8. Brief why/explanation
9. How to test
10. Internal behavior/trade-offs when important

Do not mechanically include every section for trivial changes.

Teach progression and WHY:
Polling → understand limitations → SSE → WebSockets.
Cache → in-memory → LRU → LFU → Redis → Pub/Sub → Distributed Lock.
Queue → worker → retry → backoff → DLQ → Mini Kafka → Kafka → partitions → consumer groups → offsets → event architecture.

## Production Mindset

For each feature consider security, authentication/authorization, concurrency, consistency, scalability, availability, performance, observability, retries, idempotency, timeouts, backpressure, resource cleanup, and failure handling.

The final goal is that I can independently implement, reason about, debug, scale, and explain this system in a System Design interview.

“Do not write implementation code unless I explicitly ask. Teach me one step at a time, let me implement it, and review my code when I share it.”