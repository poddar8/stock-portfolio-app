# 📈 Stock Portfolio Manager

Full-stack real-time stock portfolio management app.

## Tech Stack

* **Frontend:** React 18 + TypeScript + Vite + Apollo Client + Tailwind CSS + Recharts
* **Backend:** Java 17 + Spring Boot 3.2 + Spring GraphQL + Spring Security OAuth2 + PostgreSQL
* **Auth:** GitHub OAuth2 + JWT
* **Infra:** Docker + Docker Compose

## 🚀 Quick Start

```bash
# 1. Clone and configure
cp .env.example .env
# Edit .env - add GitHub OAuth credentials

# 2. Create GitHub OAuth App
# Go to: https://github.com/settings/developers -> New OAuth App
# Homepage URL: http://localhost:3000
# Callback URL: http://localhost:8080/login/oauth2/code/github
# Copy Client ID \& Secret to .env

# 3. Run with Docker
docker-compose up --build

# Frontend:  http://localhost:3000
# GraphiQL:  http://localhost:8080/graphiql
```

## 🛠️ Local Development (without Docker)

**Database** (requires PostgreSQL running locally):

psql -h localhost -U postgres ( this worked)

```bash
psql -c "CREATE DATABASE stockportfolio;"
psql -c "CREATE USER portfolio\_user WITH PASSWORD 'portfolio\_pass';"
psql -c "GRANT ALL ON DATABASE stockportfolio TO portfolio\_user;"
```

**Backend:**

```bash
cd backend
./mvnw spring-boot:run
# OR: mvn spring-boot:run
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
# Opens at http://localhost:5173
```

## 📋 CSV Import Format

```
date,ticker,exchange,type,quantity,price,currency,broker,accountType,institute
2024-01-15,AAPL,NASDAQ,BUY,10,185.50,USD,Questrade,TFSA,TD Bank
2024-02-20,RELIANCE,NSE,BUY,100,2450.00,INR,Zerodha,NRO,HDFC Bank
2024-03-01,SHOP,TSX,BUY,5,80.00,CAD,IBKR,RRSP,RBC
```

## 📊 Features

* ✅ GitHub OAuth Authentication
* ✅ Portfolio Dashboard with real-time price refresh (Yahoo Finance API)
* ✅ Multi-currency support (USD, CAD, INR) with live conversion
* ✅ FIFO cost basis calculation for realized P\&L
* ✅ Stock detail popup (realized/unrealized P\&L + dividends)
* ✅ Filter closed positions (toggle)
* ✅ Sortable portfolio table (allocation, value, P\&L%)
* ✅ Allocation donut chart + Recent activity feed
* ✅ Futures \& Options tracking (separate table)
* ✅ Dividend tracking with portfolio total
* ✅ Bulk CSV import with error reporting
* ✅ Cash management (deposit/withdraw/transfer per account type)
* ✅ Account types: TFSA, Personal, Corporate, RRSP, FHSA, NRO, BKP, PDP
* ✅ Role-based access (Admin / Normal User)
* ✅ User Management Dashboard (Admin only)

## 🏗️ Deployment (AWS / GCP Free Tier)

See `deployment/` folder for Kubernetes manifests and Terraform configs.

