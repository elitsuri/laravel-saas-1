# Laravel SaaS

> Multi-tenant SaaS with Laravel, Stripe billing, and teams

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
PHP, Laravel, MongoDB, Redis

## 🏗️ Architecture
Backend service with PHP, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/laravel-saas
cd laravel-saas

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
