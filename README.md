# 🐛 Issue Tracker MVP

A production-ready issue tracking application built with Angular 19, Spring Boot 3.2, and PostgreSQL. Features real-time updates via WebSocket, role-based access control, and OAuth2 authentication.

## 📋 Table of Contents

- [Tech Stack](#-tech-stack)
- [Features](#-features)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
- [API Documentation](#-api-documentation)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Trade-offs & Decisions](#-trade-offs--decisions)
- [If I Had 2 More Days](#-if-i-had-2-more-days)

## 🛠 Tech Stack

### Backend

| Technology      | Version | Purpose                        |
| --------------- | ------- | ------------------------------ |
| Java            | 17 LTS  | Runtime                        |
| Spring Boot     | 3.2.0   | Framework                      |
| Spring Security | 6.x     | Authentication & Authorization |
| Spring Data JPA | 3.x     | Data Access                    |
| PostgreSQL      | 15      | Database                       |
| Flyway          | 9.x     | Database Migrations            |
| JWT             | -       | Token-based Authentication     |
| WebSocket/STOMP | -       | Real-time Updates              |
| Testcontainers  | -       | Integration Testing            |
| Lombok          | -       | Boilerplate Reduction          |

### Frontend

| Technology       | Version | Purpose              |
| ---------------- | ------- | -------------------- |
| Angular          | 19      | Framework            |
| Angular Material | 19      | UI Components        |
| NgRx             | 18      | State Management     |
| RxJS             | 7.x     | Reactive Programming |
| STOMP.js         | -       | WebSocket Client     |
| TypeScript       | 5.6     | Language             |
| SCSS             | -       | Styling              |

### Infrastructure

| Technology     | Purpose                         |
| -------------- | ------------------------------- |
| Docker         | Containerization                |
| Docker Compose | Multi-container Orchestration   |
| Nginx          | Frontend Server & Reverse Proxy |

## ✨ Features

### Core Functionality

- ✅ **User Authentication** - Email/password signup & login with JWT tokens
- ✅ **OAuth2 Integration** - Sign in with Google and GitHub
- ✅ **Project Management** - Create, edit, delete projects with unique keys
- ✅ **Issue Tracking** - Full CRUD with status, priority, tags, assignments
- ✅ **Comments** - Add/delete comments on issues
- ✅ **Activity Logging** - Track all changes to issues

### Technical Features

- ✅ **Role-Based Access Control** - Admin, Member, Viewer roles
- ✅ **Real-time Updates** - WebSocket notifications for issue changes
- ✅ **Server-side Pagination** - Efficient handling of large datasets
- ✅ **Dynamic Filtering** - Filter issues by project, status, priority, search
- ✅ **Responsive Design** - Works on desktop, tablet, and mobile
- ✅ **Optimistic UI Updates** - Instant feedback with background sync

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND                                 │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐    │
│  │  Angular  │  │   NgRx    │  │  Material │  │  STOMP.js │    │
│  │Components │◄─│   Store   │◄─│    UI     │  │ WebSocket │    │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘    │
└─────────────────────────────┬───────────────────────────────────┘
                              │ HTTP/WS
┌─────────────────────────────▼───────────────────────────────────┐
│                         BACKEND                                  │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐    │
│  │Controllers│◄─│  Services │◄─│ Security  │  │ WebSocket │    │
│  │  (REST)   │  │ (Business)│  │  (JWT)    │  │  (STOMP)  │    │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘    │
│        │              │                                          │
│  ┌─────▼──────────────▼─────┐                                   │
│  │      Spring Data JPA      │                                   │
│  │    Repositories & Specs   │                                   │
│  └───────────────────────────┘                                   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────────┐
│                       POSTGRESQL                                 │
│  Users │ Projects │ Issues │ Comments │ Activity_Logs           │
└─────────────────────────────────────────────────────────────────┘
```

## 🚀 Getting Started

### Prerequisites

- Java 17+ (for backend development)
- Node.js 20+ (for frontend development)
- Docker & Docker Compose (for containerized deployment)
- PostgreSQL 15+ (for local development without Docker)

### Option 1: Docker Compose (Recommended)

```bash
# Clone the repository
git clone <repository-url>
cd Sitepen

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

Access the application:

- Frontend: http://localhost
- Backend API: http://localhost:8080/api
- PostgreSQL: localhost:5432

### Option 2: Local Development

#### Start PostgreSQL

```bash
# Using Docker
docker run -d \
  --name postgres-issuetracker \
  -e POSTGRES_DB=issuetracker \
  -e POSTGRES_USER=issuetracker \
  -e POSTGRES_PASSWORD=issuetracker \
  -p 5432:5432 \
  postgres:15-alpine
```

#### Start Backend

```bash
cd backend
./mvnw spring-boot:run
```

#### Start Frontend

```bash
cd frontend
npm install
npm start
```

Access:

- Frontend: http://localhost:4200
- Backend API: http://localhost:8080/api

### Default Test Users (from seed data)

| Email             | Password | Role   |
| ----------------- | -------- | ------ |
| admin@example.com | password | ADMIN  |
| alice@example.com | password | MEMBER |
| bob@example.com   | password | MEMBER |

## 📚 API Documentation

### Authentication

| Method | Endpoint            | Description            |
| ------ | ------------------- | ---------------------- |
| POST   | `/api/auth/signup`  | Register new user      |
| POST   | `/api/auth/login`   | Login with credentials |
| POST   | `/api/auth/refresh` | Refresh access token   |
| GET    | `/api/auth/me`      | Get current user       |

### Projects

| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| GET    | `/api/projects`      | List all projects   |
| POST   | `/api/projects`      | Create project      |
| GET    | `/api/projects/{id}` | Get project details |
| PUT    | `/api/projects/{id}` | Update project      |
| DELETE | `/api/projects/{id}` | Delete project      |

### Issues

| Method | Endpoint                | Description                         |
| ------ | ----------------------- | ----------------------------------- |
| GET    | `/api/issues`           | List issues (paginated, filterable) |
| POST   | `/api/issues`           | Create issue                        |
| GET    | `/api/issues/{id}`      | Get issue details                   |
| GET    | `/api/issues/key/{key}` | Get issue by key                    |
| PUT    | `/api/issues/{id}`      | Update issue                        |
| DELETE | `/api/issues/{id}`      | Delete issue                        |

### Comments

| Method | Endpoint                                | Description    |
| ------ | --------------------------------------- | -------------- |
| GET    | `/api/issues/{id}/comments`             | List comments  |
| POST   | `/api/issues/{id}/comments`             | Add comment    |
| DELETE | `/api/issues/{id}/comments/{commentId}` | Delete comment |

### WebSocket Endpoints

| Destination                   | Description                   |
| ----------------------------- | ----------------------------- |
| `/ws`                         | WebSocket connection endpoint |
| `/topic/issues/{issueId}`     | Subscribe to issue updates    |
| `/topic/projects/{projectId}` | Subscribe to project updates  |

## 📁 Project Structure

```
Sitepen/
├── backend/
│   ├── src/main/java/com/issuetracker/
│   │   ├── config/          # Security, WebSocket configuration
│   │   ├── controller/      # REST API controllers
│   │   ├── domain/          # JPA entities
│   │   ├── dto/             # Data Transfer Objects
│   │   ├── exception/       # Custom exceptions & handlers
│   │   ├── repository/      # Spring Data repositories
│   │   ├── security/        # JWT, OAuth2 components
│   │   └── service/         # Business logic
│   ├── src/main/resources/
│   │   ├── db/migration/    # Flyway migrations
│   │   └── application.yml  # Configuration
│   └── src/test/            # Unit & integration tests
│
├── frontend/
│   ├── src/app/
│   │   ├── core/
│   │   │   ├── guards/      # Route guards
│   │   │   ├── interceptors/# HTTP interceptors
│   │   │   ├── models/      # TypeScript interfaces
│   │   │   ├── services/    # API services
│   │   │   └── store/       # NgRx state management
│   │   ├── features/
│   │   │   ├── auth/        # Login, signup pages
│   │   │   ├── dashboard/   # Dashboard page
│   │   │   ├── issues/      # Issue list, detail, form
│   │   │   └── projects/    # Project list, detail, form
│   │   └── shared/          # Shared components
│   └── src/environments/    # Environment configs
│
├── docker-compose.yml       # Multi-container setup
└── README.md
```

## 🗄 Database Schema

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│   users     │     │ project_members  │     │  projects   │
├─────────────┤     ├──────────────────┤     ├─────────────┤
│ id (PK)     │◄────│ user_id (FK)     │────►│ id (PK)     │
│ email       │     │ project_id (FK)  │     │ name        │
│ password    │     │ role             │     │ key (unique)│
│ name        │     └──────────────────┘     │ description │
│ role        │                              │ owner_id(FK)│
│ provider    │                              └─────────────┘
└─────────────┘                                     │
       │                                           │
       │            ┌─────────────┐                │
       │            │   issues    │◄───────────────┘
       │            ├─────────────┤
       └───────────►│ id (PK)     │
                    │ key (unique)│
                    │ title       │
                    │ description │
                    │ status      │
                    │ priority    │
                    │ tags[]      │
                    │ project_id  │
                    │ reporter_id │
                    │ assignee_id │
                    └─────────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
   ┌─────────────┐  ┌─────────────┐  ┌──────────────┐
   │  comments   │  │activity_logs│  │    (tags)    │
   ├─────────────┤  ├─────────────┤  │   (array)    │
   │ id (PK)     │  │ id (PK)     │  └──────────────┘
   │ content     │  │ action      │
   │ issue_id    │  │ field       │
   │ author_id   │  │ old_value   │
   │ created_at  │  │ new_value   │
   └─────────────┘  │ issue_id    │
                    │ user_id     │
                    └─────────────┘
```

## ⚖️ Trade-offs & Decisions

### 1. **PostgreSQL vs MongoDB**

**Chose PostgreSQL** because:

- Strong relational integrity between Users, Projects, and Issues
- ACID compliance for concurrent updates
- Complex queries with JOINs for reporting
- JSON support via JSONB if needed later
- Production-proven for issue tracking systems (like Jira uses PostgreSQL)

### 2. **NgRx vs Signals/Services**

**Chose NgRx** because:

- Predictable state mutations with Redux pattern
- Time-travel debugging in development
- Effects cleanly separate side effects from components
- Better for complex async flows (WebSocket, API calls)
- Scalable as application grows

### 3. **JWT vs Session-based Auth**

**Chose JWT** because:

- Stateless - easier to scale horizontally
- Works well with WebSocket authentication
- Mobile-friendly (future consideration)
- Can include user claims for quick access checks

**Trade-off**: Tokens can't be instantly invalidated. Mitigated with short expiry (1 hour) + refresh tokens.

### 4. **Spring Data JPA vs MyBatis**

**Chose JPA** because:

- Faster development with derived queries
- Specification API for dynamic filtering
- Better integration with Spring ecosystem
- Entity relationships mapped automatically

**Trade-off**: Less control over SQL. Complex queries might need `@Query` annotations.

### 5. **Single API vs Microservices**

**Chose Monolith** because:

- MVP scope - faster development
- Simpler deployment and debugging
- Can be decomposed later if needed
- Reduced infrastructure complexity

### 6. **WebSocket for Real-time vs Polling**

**Chose WebSocket with STOMP** because:

- True real-time updates
- Lower server load than polling
- STOMP provides pub/sub abstraction
- SockJS fallback for older browsers

## 🚧 If I Had 2 More Days

### High Priority

1. **File Attachments**
   - Allow uploading files/images to issues
   - S3/MinIO integration for storage
   - Thumbnail generation for images

2. **Advanced Search**
   - Full-text search across issues
   - Elasticsearch integration
   - Saved search filters

3. **Email Notifications**
   - Notify on assignment changes
   - Daily digest of updates
   - Configurable notification preferences

### Medium Priority

4. **Issue Relationships**
   - Parent/child issues (sub-tasks)
   - Linked issues (blocks, relates to)
   - Dependency graphs

5. **Kanban Board View**
   - Drag-and-drop status changes
   - Swimlanes by assignee/priority
   - WIP limits

6. **Reports & Analytics**
   - Burndown charts
   - Time tracking
   - Issue resolution metrics

### Nice to Have

7. **Bulk Operations**
   - Bulk edit multiple issues
   - Import/export (CSV, JSON)
   - Issue templates

8. **Audit Log UI**
   - View all changes across projects
   - Filter by user, date, action
   - Export audit trails

9. **Customization**
   - Custom fields per project
   - Custom workflows/statuses
   - Theme customization

10. **Mobile App**
    - React Native or Flutter
    - Push notifications
    - Offline support

## 📄 License

MIT License - see LICENSE file for details.

---

**Built with ❤️ using Angular, Spring Boot, and PostgreSQL**
