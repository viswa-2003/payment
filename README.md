💳 Payment Orchestrator
A production-grade full-stack payment gateway system inspired by real-world platforms like Razorpay and Stripe.
This project demonstrates asynchronous payment processing, distributed systems concepts, job queues, and webhook reliability beyond basic CRUD applications.

Developed by Viswanadham Tamada
GitHub: https://github.com/viswa-2003/payment

🛠 Tech Stack (PERN + Redis)
Microservices-inspired, containerized architecture:

Database: PostgreSQL 15

Backend: Node.js + Express

Queue & Caching: Redis 7 + BullMQ

Frontend (Dashboard): React + Vite + Tailwind CSS

Checkout Page: React (Isolated Micro-Frontend)

Orchestration: Docker & Docker Compose

✨ Key Features
Merchant Dashboard

Secure admin portal

View transactions, refunds, and webhook logs

API key & secret management

Hosted Checkout Page

Isolated checkout micro-frontend

Supports UPI & Card payments

Credit card Luhn validation implemented

Asynchronous Payment Engine

Redis-backed BullMQ job queue

High-throughput processing without blocking APIs

Reliable Webhooks

Automatic merchant notifications

Exponential backoff retry logic (up to 5 attempts)

Refund System

Supports full & partial refunds

Ledger-based reconciliation

Idempotency Keys

Prevents duplicate transaction processing

Safe retries for network failures

⚡ How to Run the Project
1️⃣ Clone the repository
bash
Copy code
git clone https://github.com/viswa-2003/payment.git
cd payment
2️⃣ Start all services using Docker
bash
Copy code
docker-compose up -d --build
⏳ Allow ~30 seconds for database initialization and seeding.

3️⃣ Verify running containers
You should see 6 running containers:

api

worker

db

redis

dashboard

checkout

🌐 Services Map
Service	URL	Description
Backend API	http://localhost:8000	Core payment APIs
Merchant Dashboard	http://localhost:3000	Admin & analytics UI
Checkout Page	http://localhost:3001	Customer payment interface

🧪 Quick Test Flow
🔐 1. Login to Merchant Dashboard
URL: http://localhost:3000

Email: test@example.com

Secret: secret_test_xyz789

📦 2. Create an Order
bash
Copy code
curl -X POST http://localhost:8000/api/v1/orders \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: key_test_abc123" \
  -H "X-Api-Secret: secret_test_xyz789" \
  -d '{"amount": 50000, "currency": "INR", "receipt": "demo_1"}'
💰 3. Process Payment
Copy the order_id from the response

Open in browser:

bash
Copy code
http://localhost:3001/checkout?order_id=YOUR_ORDER_ID
✅ 4. Complete Transaction
Use test UPI ID: test@upi

Transaction status updates automatically on the dashboard via webhooks

📌 Why This Project Matters
This project demonstrates:

Real-world payment gateway architecture

Async job processing & queues

Distributed system reliability

Dockerized microservices

Enterprise-level backend design

Perfect for backend / full-stack interviews and resume shortlisting.

📄 License
This project is for educational and portfolio purposes.

