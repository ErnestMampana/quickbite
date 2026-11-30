# QuickBite — Cloud-Native Food Ordering & Delivery Platform

QuickBite is a distributed, event-driven microservices platform built with **Java 21**, **Spring Boot**, **Apache Kafka**, **PostgreSQL**, **Docker**, and **Kubernetes**. It powers end-to-end food ordering—from restaurant onboarding and multi-image menu management to cart checkout, Paystack payment processing, real-time order lifecycle state transitions, and customer notifications.

---

## Architecture Overview

QuickBite follows a domain-driven microservices architecture fronted by a centralized API Gateway, combining synchronous REST/OpenFeign communication for immediate queries with asynchronous Kafka event streaming for decoupled state progression.

```text
                        ┌──────────────────────┐
                        │     API Gateway      │
                        │    (Port: 8080)      │
                        └──────────┬───────────┘
                                   │
       ┌───────────────┬───────────┼───────────┬───────────────┐
       ▼               ▼           ▼           ▼               ▼
┌─────────────┐ ┌─────────────┐ ┌──────┐ ┌───────────┐ ┌───────────────┐
│ Auth        │ │ Restaurant  │ │ Cart │ │ Order &   │ │ Payment       │
│ Service     │ │ Service     │ │ Svc  │ │ Ops Svc   │ │ Service       │
│ (8081)      │ │ (8082)      │ │(8083)│ │ (8084)    │ │ (8086)        │
└─────────────┘ └──────┬──────┘ └──────┘ └─────┬─────┘ └───────┬───────┘
                       │                       │               │
                       │    ┌──────────────────┼───────────────┘
                       │    │                  │
                       ▼    ▼                  ▼
                ┌──────────────────┐   ┌───────────────┐
                │   PostgreSQL     │   │ Apache Kafka  │
                │ (5432)           │   │ (KRaft 9092)  │
                └──────────────────┘   └───────┬───────┘
                                               │
                                               ▼
                                       ┌───────────────┐
                                       │ Notification  │
                                       │ Service       │
                                       └───────┬───────┘
                                               │
                                               ▼
                                       ┌───────────────┐
                                       │   Mailpit     │
                                       │ (1025 / 8025) │
                                       └───────────────┘
```

### Microservices Breakdown

| Service | Port | Responsibility |
| :--- | :--- | :--- |
| **`api-gateway`** | `8080` | Single entry point, JWT validation, request routing, and header forwarding. |
| **`authentication-service`** | `8081` | User registration, authentication, JWT issuance, and user profile lookups. |
| **`restaurant-service`** | `8082` | Restaurant onboarding, operating status, and menu catalog with multi-image storage (1–5 images per item). |
| **`cart-service`** | `8083` | Customer shopping cart management and checkout initiation. |
| **`order-and-operations-service`** | `8084` | Order creation, state-pattern lifecycle (`PENDING_PAYMENT` → `PAID` → `PREPARING` → `DISPATCHED` → `DELIVERED`), and event publishing. |
| **`payment-service`** | `8086` | Paystack payment initialization, webhook HMAC signature verification, transaction verification, and payment event publishing. |
| **`notification-service`** | — | Kafka consumer listening to order and payment events to dispatch transactional emails via Mailpit. |

---

## Tech Stack

* **Core Backend:** Java 21, Spring Boot, Spring Security, Spring Data JPA, Hibernate (JSONB support)
* **Inter-Service Communication:** Spring Cloud OpenFeign, Spring `RestClient`, Apache Kafka (KRaft mode)
* **Databases & Storage:** PostgreSQL 17, Local File Storage (abstracted via `FileStorageService` for seamless AWS S3 migration)
* **External Integrations:** Paystack API (ZAR transactions & webhooks), Mailpit (SMTP testing)
* **Containerization & Orchestration:** Docker, Kubernetes (Docker Desktop), Kafka UI
* **CI/CD & Testing:** GitHub Actions (CI + self-hosted CD), JUnit 5, Mockito, MockMvc

---

## Event-Driven Flows (Kafka Topics)

| Topic | Producer | Consumer(s) | Purpose |
| :--- | :--- | :--- | :--- |
| `quickbite-order-events` | `order-service` | `notification-service` | Broadcasts newly placed orders. |
| `payment-events` | `payment-service` | `order-service`, `notification-service` | Confirms verified Paystack `SUCCESS` or `FAILED` payments. |
| `quickbite-order-status-events` | `order-service` | `notification-service` | Publishes order state transitions (Paid, Kitchen Accepted, Dispatched, Delivered). |

---

## Getting Started

### Prerequisites

* **Java 21** (Temurin / OpenJDK)
* **Maven 3.9+** (or included `./mvnw` wrapper)
* **Docker Desktop** with **Kubernetes** enabled
* **kubectl** CLI configured to `docker-desktop` context
* **Paystack Test API Keys** (for payment initialization & verification)

---

### Running on Kubernetes (Docker Desktop)

#### 1. Build All Service JARs & Docker Images
From the repository root, package each microservice and build its local Docker image:

```powershell
\$services = @("api-gateway", "authentication-service", "restaurant-service", "cart", "order-service", "payment-service", "notification-service")

foreach (svc in services) {
    Push-Location \$svc
    ./mvnw clean package -DskipTests
    Pop-Location
}

docker build -t quickbite/api-gateway:1.0 ./api-gateway
docker build -t quickbite/authentication-service:1.0 ./authentication-service
docker build -t quickbite/restaurant-service:1.0 ./restaurant-service
docker build -t quickbite/cart-service:1.0 ./cart
docker build -t quickbite/order-service:1.0 ./order-service
docker build -t quickbite/payment-service:1.0 ./payment-service
docker build -t quickbite/notification-service:1.0 ./notification-service
```

#### 2. Apply Secrets & Kubernetes Manifests
Create your secrets (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `PAYSTACK_SECRET_KEY`, `APP_SECURITY_JWT_SECRET`) and deploy the infrastructure and services:

```powershell
kubectl apply -f k8s/
kubectl get pods
```

#### 3. Access Local Dashboards & Endpoints
* **API Gateway:** `http://localhost:8080`
* **Kafka UI (via port-forward):**
  ```powershell
  kubectl port-forward svc/quickbite-kafka-ui 8090:8080
  ```
  Open `http://localhost:8090` to inspect topics, consumer groups, and live JSON events.
* **Mailpit Web Inbox (via port-forward):**
  ```powershell
  kubectl port-forward svc/mailpit 8025:8025
  ```
  Open `http://localhost:8025` to view order confirmation and receipt emails.

---

## Key API Endpoints (via API Gateway `:8080`)

### Authentication
* `POST /api/v1/auth/register` — Register a new customer, restaurant owner, or driver
* `POST /api/v1/auth/login` — Authenticate and receive a JWT

### Restaurants & Menu Catalog
* `POST /api/v1/restaurants` — Register a new restaurant
* `POST /api/v1/restaurants/{restaurantId}/menu` (`multipart/form-data`) — Upload a menu item with JSON metadata (`data`) and 1–5 product images (`images`)

### Orders & Lifecycle Management
* `POST /api/v1/orders` — Place a new order (validates active restaurant via OpenFeign)
* `PATCH /api/v1/orders/{id}/pay` — Initiate Paystack payment and retrieve `authorizationUrl`
* `PATCH /api/v1/orders/{id}/accept` — Restaurant accepts order into kitchen
* `PATCH /api/v1/orders/{id}/dispatch` — Dispatch order to delivery driver
* `PATCH /api/v1/orders/{id}/complete` — Mark order delivery as completed

### Payments (Paystack)
* `POST /api/v1/payments/initialize` — Initialize a ZAR Paystack transaction
* `GET /api/v1/payments/verify?reference={ref}` — Callback endpoint to verify Paystack payment and trigger Kafka `payment-events`
* `POST /api/v1/payments/webhook` — Paystack server-to-server webhook verified via HMAC-SHA512 signature

---

## CI/CD Pipeline

Each microservice includes a path-filtered **GitHub Actions** workflow under `.github/workflows/`:
1. **Continuous Integration (`build`):** Spins up ephemeral PostgreSQL 17 and Apache Kafka 3.9 (KRaft) service containers, compiles the project on Java 21, and executes JUnit 5 unit and integration tests (`./mvnw clean verify`).
2. **Continuous Deployment (`deploy`):** Triggered automatically on merges to `main` via a local self-hosted runner—rebuilds the JAR and Docker image, applies Kubernetes manifests, and verifies rollout health (`kubectl rollout status`).

---

## Roadmap

* [ ] Migrate `FileStorageService` implementation from local persistent storage to **AWS S3**
* [ ] Add driver assignment and real-time delivery tracking updates
* [ ] Implement distributed tracing across services (Micrometer + Zipkin/Tempo)
