# PrimeTrade Alerts: Web3 Crypto Watchlist & Price Alert Platform

PrimeTrade Alerts is a secure, scalable Web3-themed crypto portfolio alert system built for the **PrimeTrade.ai** hiring team evaluation. It features a layered Node.js + Express + TypeScript API, a sqlite database running via Prisma ORM, and a highly polished React.js single-page application dashboard.

Instead of a generic boilerplate "todo list," this project focuses on a domain-aligned business case: allowing traders to select crypto assets, monitor price changes, set price triggers, and simulate real-time price feeds.

---

## 🚀 Key Highlights & Architectural Decisions

- **Domain-Specific Theme**: Built around Web3 trading alerts to showcase alignment with trading intelligence platforms.
- **Advanced JWT Token Security**: Implements dual Access/Refresh token rotation. Tokens are stored in HTTP-Only, Secure, SameSite cookies to protect against XSS and CSRF attacks. A standard authorization bearer fallback is supported for API testing tools.
- **Layered Clean Architecture**: Strict separation of concerns (Routes → Validators → Controllers → Services → Data Access/ORM).
- **Schema-Based Input Validation**: Fully validated requests via Zod. Invalid JSON bodies or format mismatches are rejected at the middleware level with detailed error messaging.
- **Automated Price-Alert Engine**: Changing an asset price automatically scans, matches, and triggers pending price alerts.
- **Interactive Live Simulator**: The admin panel features a live simulator that fluctuates asset prices by up to 2.5% every 3 seconds to demonstrate real-time alert triggers dynamically in the UI.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Runtime** | Node.js (v20+), TypeScript |
| **API Framework** | Express.js |
| **ORM & Database** | Prisma Client, SQLite (for zero-setup evaluation, easily swappable to PostgreSQL) |
| **Auth & Encryption** | JWT (`jsonwebtoken`), `bcryptjs` password hashing |
| **Security Middlware** | `helmet` (HTTP Headers), `express-rate-limit` (brute-force defense), `cors` |
| **Validation** | `zod` |
| **API Documentation** | Swagger UI (`swagger-jsdoc` & `swagger-ui-express`) |
| **Frontend UI** | React.js (via Vite), Custom Premium HSL CSS |
| **Containerization** | Docker, Docker Compose |

---

## 📂 Project Structure

```
├── backend/
│   ├── prisma/             # Prisma schema, migrations, and database seed
│   ├── src/
│   │   ├── config/         # Winston logger, db connection, JWT/Swagger configs
│   │   ├── controllers/    # API Request controllers (Auth, Asset, Alert)
│   │   ├── middlewares/    # Custom Error Handler, RBAC Auth, Zod Validation
│   │   ├── models/         # Zod request validation schemas
│   │   ├── routes/         # Express Router endpoints (v1 prefixing)
│   │   ├── services/       # Core business logic (auth checks, price evaluations)
│   │   ├── types/          # Custom TypeScript Request interface overrides
│   │   └── index.ts        # Express App entry point
│   ├── Dockerfile
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── components/     # UI widgets and layouts
│   │   ├── services/       # Credentials-aware fetch client (intercepts 401s for refresh)
│   │   ├── styles/         # Custom dark-theme Web3 stylesheet
│   │   ├── App.jsx         # Dashboard state coordinator
│   │   └── main.jsx        # App bootstrapping
│   ├── Dockerfile
│   └── index.html
├── docker-compose.yml      # Orchestrates full stack deployment
└── README.md               # Main instructions & scalability notes
```

---

## 🚀 Getting Started

You can run this project either via **Docker Compose** (recommended for zero-dependency runs) or **Locally**.

### Option A: Run via Docker Compose (Recommended)
This spins up the Nginx-hosted React frontend on port 3000, database, and backend on port 5000:
```bash
docker-compose up --build
```
- Frontend UI: `http://localhost:3000`
- API Documentation (Swagger): `http://localhost:5000/api-docs`

---

### Option B: Local Setup & Manual Run

#### 1. Setup Backend
1. Open a terminal and navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up the local SQLite database and seed initial assets:
   ```bash
   npx prisma migrate dev --name init
   ```
4. Start the backend development server:
   ```bash
   npm run dev
   ```
   The API will start at `http://localhost:5000`.

#### 2. Setup Frontend
1. Open a second terminal window and navigate to the frontend folder:
   ```bash
   cd ../frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite React development server:
   ```bash
   npm run dev
   ```
   The client will start at `http://localhost:3000` or `http://localhost:5173`. Open the designated URL in your browser.

---

## 🔐 Seeded Test Accounts

When the database is seeded, two credentials are preloaded for testing the **Role-Based Access Control (RBAC)**:

| Role | Email | Password | Allowed Capabilities |
| :--- | :--- | :--- | :--- |
| **Normal User** | `user@primetrade.ai` | `user23` *(Seeded as `user123`)* | Create, view, delete their own alerts. Cannot modify global assets. |
| **Administrator** | `admin@primetrade.ai` | `admin123` | Perform CRUD on global crypto assets (BTC, SOL), view all user alerts, and trigger live price stream simulations. |

---

## 📄 Database Relational Schema

Our schema manages relationships cleanly:

```mermaid
erDiagram
    USER ||--o{ PRICE_ALERT : creates
    USER {
        string id PK
        string email UK
        string password
        string name
        string role "USER | ADMIN"
        datetime createdAt
    }
    
    CRYPTO_ASSET ||--o{ PRICE_ALERT : matches
    CRYPTO_ASSET {
        string id PK
        string symbol UK
        string name
        float price
        float change24h
        datetime createdAt
    }
    
    PRICE_ALERT {
        string id PK
        string userId FK
        string assetId FK
        float targetPrice
        string condition "ABOVE | BELOW"
        string status "PENDING | TRIGGERED"
        datetime createdAt
    }
```

---

## 📈 Scalability Blueprint

To move this monolith codebase to a production environment handling millions of real-time transactions, we propose the following scaling strategies:

### 1. In-Memory Caching (Redis)
- **Database Relief**: Frequently queried static data (like the global list of active cryptocurrency symbols or basic user profiles) will be cached in Redis with a Time-To-Live (TTL) configuration.
- **Rate-Limiter Storage**: The current rate-limiter is memory-based. In production, we will connect it to a shared Redis cluster to prevent memory leaks and coordinate request rate calculations across multiple stateless server nodes.

### 2. Live Price-Alerts Pipeline (Event-Driven Architecture)
Instead of matching price alerts synchronously within the REST API, we decouple it using a message queue:
- **Data Ingestion**: A Web3 price oracle or exchange API sends price tick updates to an Apache Kafka or RabbitMQ message broker.
- **Worker Microservices**: Lightweight worker services subscribe to the price updates queue. These workers pull updates and verify them against price thresholds (using a Redis set containing `(assetId, targetPrice)` indices for immediate $O(1)$ lookups).
- **Websockets for Delivery**: Once an alert triggers, an alert worker publishes a notification to a WebSocket service cluster, pushing push notifications/emails instantly to active frontend connections.

### 3. Load Balancing & Horizontal Auto-Scaling
- **Stateless Web Nodes**: The Node.js Express server is fully stateless (since auth tokens are signed JWTs validated using a secret, rather than relying on session storage).
- **Gateway Distribution**: An Nginx load balancer or AWS Application Load Balancer (ALB) routes traffic across multiple instances in a Docker Swarm or Kubernetes cluster.
- **Horizontal Scaling**: Auto-scaling rules will spin up new API containers when average CPU usage exceeds 70%, protecting the system from high traffic spikes during market volatility.

### 4. Database Scaling
- **PostgreSQL Read Replicas**: Transitioning the database from SQLite to PostgreSQL. We will route heavy reading queries (like standard price feeds and user dashboards) to dedicated read replicas while database write operations (registration, setting alerts) hit the primary instance.
- **Partitioning**: Partitioning the `PriceAlert` table by status (`PENDING` vs `TRIGGERED`) or by dates. Since triggered alerts are historical logs, moving them to a cold-storage partition improves transaction performance on active alerts.
#   T i t a n A P I  
 