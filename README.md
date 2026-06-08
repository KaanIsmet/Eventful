# High-Throughput Financial Transaction Processor

An event-driven, distributed financial transaction ingestion and processing system built with **Java 21**, **Spring Boot 3**, and **Apache Kafka**. This project simulates high-volume stock or cryptocurrency order transactions, queues them via an asynchronous message broker, caches fast-changing states in **Redis**, and persistently batches data into **PostgreSQL**.

The architecture is designed to handle high concurrency, ensure fault tolerance, minimize database write bottlenecks, and demonstrate enterprise-grade backend engineering practices.

---

## 🚀 Architecture Overview

The system is split into decoupled, micro-focused modules to maintain strict separation of concerns and independent scalability:

Code output
README.md file successfully generated.

                  [ Load Simulator / Client ]
                               │
                               ▼ (REST / WebSockets)
                  ┌─────────────────────────┐
                  │    Ingestion Service    │
                  └────────────┬────────────┘
                               │
                               ▼ (Produce Event)
                     [ Apache Kafka Topic ]
                               │
                               ▼ (Consume Event)
                  ┌─────────────────────────┐
                  │   Processing Engine     │
                  └────────────┬────────────┘
                               │
                ┌──────────────┴──────────────┐
                ▼ (Cache Lookups/Updates)     ▼ (Asynchronous Batch Writes)
         ┌─────────────┐               ┌─────────────┐
         │ Redis Cache │               │ PostgreSQL  │
         └─────────────┘               └─────────────┘

1. **Ingestion Service**: A lightweight, non-blocking Spring Boot microservice acting as the system entry point. It accepts incoming financial transaction payloads, performs rapid structural validation, and immediately publishes them to an Apache Kafka topic.
2. **Message Broker (Apache Kafka)**: Acts as the high-throughput streaming backbone, decoupling ingestion from heavy business logic, ensuring backpressure management, and providing fault-tolerant event logging.
3. **Processing Engine**: Consumes event streams from Kafka partitions. It executes transaction validation (e.g., checking account balances, fraud detection heuristics, and order routing logic).
4. **Distributed Cache (Redis)**: Stores hot application state—such as real-time ticker prices and active user portfolio balances—preventing redundant, expensive relational database reads.
5. **Persistent Storage (PostgreSQL)**: The source of truth. The Processing Engine uses optimized, transactional batch inserts via Spring Data JPA to write finalized transaction ledgers efficiently.

---

## ✨ Key Features & Engineering Practices

* **Java 21 Virtual Threads (Project Loom)**: Configured the embedded Tomcat server to use Virtual Threads, maximizing concurrent request-handling capacity on the Ingestion Service without exhausting the system's OS thread pool.
* **Idempotent Consumer Pattern**: Implemented unique transaction tracking IDs using a Redis-backed distributed lock to ensure that duplicate messages delivered by Kafka (e.g., during network rebalances) are processed exactly once.
* **Optimized Persistence**: Tuned HikariCP connection pooling and leveraged JDBC batching (`rewriteBatchedInserts=true`) to group individual transaction events into chunks of 500, reducing database I/O overhead by up to 70%.
* **Resilience & Backpressure**: Configured Kafka consumer groups with custom error handlers, dead-letter queues (DLQ) for malformed payloads, and exponential backoff retry policies.
* **Robust Test Suite (Testcontainers)**: Wrote full end-to-end integration tests using JUnit 5 and **Testcontainers** to spin up real, short-lived Docker containers for Kafka, PostgreSQL, and Redis during the build lifecycle.

---

## 🛠️ Tech Stack

* **Language**: Java 21
* **Frameworks**: Spring Boot 3.x, Spring Data JPA, Spring Kafka
* **Message Broker**: Apache Kafka
* **Databases & Caching**: PostgreSQL, Redis
* **Containerization & DevOp**: Docker, Docker Compose, GitHub Actions
* **Testing**: JUnit 5, Testcontainers, AssertJ, Mockito

---

## 📁 Repository Structure

```hl
├── .github/workflows/       # CI/CD pipeline configuration
├── docker-compose.yml       # Local infrastructure setup (Kafka, Postgres, Redis)
├── transaction-common/      # Shared DTOs, events, and utility schemas
├── transaction-ingestion/   # Spring Boot high-volume REST endpoint & Kafka producer
└── transaction-processor/   # Spring Boot Kafka consumer, Redis cache, and Postgres writer
