
# Payment Orchestrator

## 🚀 Project Overview
Welcome to the Payment Orchestrator—a production-grade **Full-Stack Payment Gateway** designed to replicate the architecture of industry-leading payment processors like Razorpay and Stripe.

This project demonstrates enterprise-level concepts beyond standard CRUD operations, including **concurrent transaction processing, asynchronous job queues, and webhook delivery systems**. It solves real-world distributed systems challenges such as maintaining data consistency across merchant dashboards and customer checkout sessions.

The system enables merchants to onboard, process secure payments, and track transaction lifecycles in real-time. It includes fault injection to simulate network latency and bank failures, showcasing system resilience.

## 🛠 Tech Stack (PERN + Redis)
Microservices-inspired architecture using containerized components:
- **Database:** PostgreSQL 15
- **Backend:** Node.js + Express
- **Queue & Caching:** Redis 7 + BullMQ
- **Frontend:** React + Vite + TailwindCSS
- **Orchestration:** Docker & Docker Compose

## ✨ Key Features
- **Merchant Dashboard:** Secure admin portal with analytics, transaction history, and API credential management
- **Hosted Checkout Page:** Isolated micro-frontend supporting UPI and Credit Card payments (Luhn validation included)
- **Async Payment Engine:** Redis-backed job queue for high-throughput transaction processing without blocking API requests
- **Resilient Webhooks:** Automatic merchant notifications with exponential backoff retry logic (up to 5 attempts)
- **Refund System:** Partial and full refund support with ledger reconciliation
- **Idempotency Keys:** Prevents duplicate transaction processing

## ⚡ How to Run It

1. **Clone the repository:**
    ```bash
    git clone https://github.com/vinodkumarpeddi/Payment
    cd Payment
    ```

2. **Start all services:**
    ```bash
    docker-compose up -d --build
    ```
    Allow ~30 seconds for database initialization and seeding.

3. **Verify deployment:**
    Confirm 6 active containers: `api`, `worker`, `db`, `redis`, `dashboard`, `checkout`

## 🌐 Services Map
| Service | URL | Purpose |
|---------|-----|---------|
| **Backend API** | `http://localhost:8000` | Core REST API for business logic |
| **Merchant Dashboard** | `http://localhost:3000` | Admin portal for transaction management |
| **Customer Checkout** | `http://localhost:3001` | Secure payment interface |

## 🧪 Quick Test Flow

1. **Login to Dashboard:**
    - Navigate to `http://localhost:3000`
    - Email: `test@example.com`
    - Secret: `secret_test_xyz789`

2. **Create an Order:**
    ```bash
    curl -X POST http://localhost:8000/api/v1/orders \
      -H "Content-Type: application/json" \
      -H "X-Api-Key: key_test_abc123" \
      -H "X-Api-Secret: secret_test_xyz789" \
      -d '{"amount": 50000, "currency": "INR", "receipt": "demo_1"}'
    ```

3. **Process Payment:**
    - Copy the order `id` from the response
    - Visit: `http://localhost:3001/checkout?order_id=YOUR_ORDER_ID`

4. **Complete Transaction:**
    - Use test UPI: `test@upi`
    - Verify status updates on the Dashboard automatically
