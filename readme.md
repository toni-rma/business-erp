# Business ERP — Local-First Management System

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=springboot)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)

A modular, **local-first** business management system (ERP) designed to provide small and medium-sized businesses with full ownership and privacy over their operational data. Built with a decoupled client-server architecture to support web, desktop, and future native Android clients.

> **Current Focus (MVP):** Scalable Inventory Management System with movement-based stock traceability.

---

## Architecture & Design Decisions

* **Decoupled Client-Server Architecture:** Business logic and data persistence live in a centralized REST API (`backend-core`), allowing multiple clients (Web, Desktop via Tauri/Electron, and native Android) to consume the same endpoints.
* **Local-First / On-Premise Model:** Businesses run their own instance locally without relying on external cloud servers, ensuring 100% data privacy.
* **Environment Profiles (Planned):** Designed to support both a production-grade `docker`/`server` profile (PostgreSQL) and a zero-configuration `standalone` profile (embedded database) by switching a single configuration property.
* **Inventory Traceability:** Stock levels are never edited directly. Every stock change is recorded as an immutable transaction (`IN`, `OUT`, `ADJUSTMENT`), ensuring auditability and preparing clean historical data for future Business Intelligence (BI) analytics.

---

## Tech Stack

### Core (Current / In Progress)
* **Backend:** Java 21, Spring Boot 3, Spring Web, Spring Data JPA, Jakarta Validation
* **Database & Migrations:** PostgreSQL, Flyway
* **Infrastructure:** Docker, Docker Compose, Maven

### Planned Modules
* **BI & Analytics Microservice:** Python, FastAPI, Pandas, NumPy
* **Frontend (Web & Desktop):** React, TypeScript, Tauri / Electron
* **Mobile:** Native Android (Java / Kotlin)
* **Security & Docs:** Spring Security + JWT, OpenAPI / Swagger
* **Testing & CI:** JUnit 5, Mockito, Pytest, GitHub Actions

---

## Project Structure

This repository is organized as a **monorepo** to keep all services and clients aligned:

```text
.
├── backend-core/          # Java + Spring Boot REST API (Inventory & Core ERP)
├── bi-service/            # (Planned) Python + FastAPI analytics microservice
├── frontend/              # (Planned) React + TypeScript web & desktop UI
├── docker-compose.yml     # (In Progress) Local PostgreSQL & service orchestration
└── README.md
```

---

## Getting Started

> *Setup instructions will be updated once the Docker Compose and Flyway database configuration are completed.*

### Prerequisites
* Java 21 (JDK)
* Docker & Docker Compose
* Git

### Running Locally (Coming Soon)
```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Start PostgreSQL container
docker compose up -d

# 3. Run the Spring Boot backend
cd backend-core
./mvnw spring-boot:run
```

---

## Roadmap

### Phase 1: Inventory Management MVP
- [x] Initialize monorepo and Spring Boot 3 project structure
- [ ] Configure PostgreSQL with Docker Compose
- [ ] Implement initial Flyway SQL migrations (`categories`, `products`, `stock_movements`)
- [ ] Build REST API for Products & Categories (CRUD with soft delete)
- [ ] Implement Stock Movements logic and automatic stock updates
- [ ] Add low-stock alert endpoints and Swagger/OpenAPI documentation
- [ ] Write unit & integration tests (JUnit 5 + Mockito)

### Phase 2: Frontend & Security
- [ ] Add authentication and role-based access control (Spring Security + JWT)
- [ ] Build initial Web/Desktop UI (React + TypeScript)

### Phase 3: Expansion & BI
- [ ] Build Python + FastAPI BI microservice for sales/stock analytics
- [ ] Add Employee & Sales management modules
- [ ] Develop native Android companion app

---

## License

This project is open source and available under the GNU GENERAL PUBLIC LICENSE.
