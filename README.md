# APIHub – API Testing & Monitoring Platform

**APIHub** is a web-based API testing and monitoring platform designed to simplify API development, testing, debugging, and performance monitoring.

It provides functionality similar to Postman, with additional API monitoring, automated testing, request history, and team collaboration capabilities.

---

## Project Overview

APIHub enables developers to create, execute, organize, test, and monitor HTTP API requests from a centralized platform.

The platform supports individual developers and development teams in managing their API workflows efficiently.

## Key Features

### 1. API Request Builder
- Send GET, POST, PUT, and DELETE requests.
- Configure request URLs and headers.
- Add query parameters.
- Send JSON request bodies.
- View formatted API responses.

### 2. Collection Management
- Create and manage API collections.
- Organize requests into folders.
- Save and reuse API requests.
- Update and delete saved collections.

### 3. Authentication Support
- Bearer Token authentication.
- Basic Authentication.
- API Key authentication.
- Secure credential management.

### 4. Response Viewer
- Display JSON and text responses.
- Show HTTP status codes.
- Measure response time.
- Display response headers.
- View response size.

### 5. API Request History
- Store previously executed requests.
- View request and response details.
- Reuse previous requests.

### 6. API Testing
- Create automated API tests.
- Validate status codes and response data.
- Execute multiple test cases.
- View test execution results.

### 7. API Monitoring
- Monitor API availability.
- Track response times.
- Identify failed requests.
- Display monitoring statistics.
- Generate monitoring reports.

### 8. Team Collaboration
- Organize shared workspaces.
- Share API collections.
- Collaborate with team members.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Programming Language | TypeScript |
| Frontend Build Tool | Vite |
| Backend | Java 21 |
| Backend Framework | Spring Boot |
| API Security | Spring Security + JWT |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Database Migration | Flyway |
| Real-time Communication | WebSocket |
| Build Tool | Maven |
| Version Control | Git & GitHub |
| Containerization | Docker |

---

## Project Architecture

APIHub follows a modular monolithic architecture.

```text
APIHub/
│
├── frontend/
│   └── React + TypeScript + Vite
│
├── backend/
│   └── Java + Spring Boot
│       ├── auth/
│       ├── user/
│       ├── workspace/
│       ├── collection/
│       ├── request/
│       ├── execution/
│       ├── history/
│       ├── testing/
│       ├── monitoring/
│       ├── notification/
│       ├── security/
│       ├── common/
│       └── config/
│
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── README.md
│
├── docs/
│   ├── REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── API_DOCUMENTATION.md
│   └── TEAM_TASKS.md
│
├── infrastructure/
│   └── docker/
│
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

Install the following software:

- Node.js 20 or later
- npm
- Java Development Kit 21
- Maven 3.9 or later
- PostgreSQL 16 or later
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Naveendra-k/APIHub.git
```

### 2. Navigate to the Project

```bash
cd APIHub
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 4. Backend Setup

Open another terminal:

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

### 5. Database Setup

1. Install and start PostgreSQL.
2. Create an APIHub database.
3. Configure database credentials in the backend environment.
4. Run the backend application.

---

## Development Workflow

We use Git feature branches to keep development organized.

| Branch | Purpose |
|---|---|
| `main` | Stable project version |
| `develop` | Combined development branch |
| `feature/backend-*` | Backend development |
| `feature/frontend-*` | Frontend development |

### Contribution Steps

1. Switch to the `develop` branch.
2. Create a feature branch.
3. Implement your assigned task.
4. Test your changes.
5. Commit and push your code.
6. Create a Pull Request into `develop`.
7. Review and merge after approval.

Example:

```bash
git switch develop
git pull origin develop
git switch -c feature/frontend-dashboard
```

---

## Team Responsibilities

| Team Member | Responsibilities |
|---|---|
| Developer 1 | Backend development – Java, Spring Boot, PostgreSQL, API execution, authentication and monitoring |
| Developer 2 | Frontend development – React, TypeScript, dashboard, API builder, collections and response viewer |

Both developers will collaborate on integration, testing, documentation, and deployment.

---

## Project Development Roadmap

- [ ] Project foundation and configuration
- [ ] User registration and login
- [ ] Workspace management
- [ ] API collection management
- [ ] API request builder
- [ ] HTTP request execution
- [ ] Response viewer
- [ ] Request history
- [ ] Authentication methods
- [ ] Automated API testing
- [ ] API monitoring
- [ ] Real-time notifications
- [ ] Team collaboration
- [ ] Docker deployment

---

## Project Status

**Currently in Development**

The initial project skeleton and repository structure have been created. Feature development and integration are planned in phases.

---

## Repository

GitHub: https://github.com/Naveendra-k/APIHub

**APIHub – Simplifying API Development, Testing & Monitoring.**