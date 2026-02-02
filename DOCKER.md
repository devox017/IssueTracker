# Docker Setup for Issue Tracker

This project can be run using Docker Compose, which will start the PostgreSQL database, Spring Boot backend, and Angular frontend.

## Prerequisites

- Docker (version 20.10 or higher)
- Docker Compose (version 2.0 or higher)

## Quick Start

1. **Build and start all services:**

   ```bash
   docker-compose up -d
   ```

2. **Access the application:**
   - Frontend: http://localhost
   - Backend API: http://localhost:8080/api
   - PostgreSQL: localhost:5432

3. **View logs:**

   ```bash
   # All services
   docker-compose logs -f

   # Specific service
   docker-compose logs -f backend
   docker-compose logs -f frontend
   docker-compose logs -f postgres
   ```

4. **Stop all services:**

   ```bash
   docker-compose down
   ```

5. **Stop and remove volumes (clears database):**
   ```bash
   docker-compose down -v
   ```

## Configuration

### Environment Variables

You can override environment variables by creating a `.env` file in the root directory:

```env
# JWT Secret (generate a secure 256-bit key)
JWT_SECRET=your-secret-key-here

# OAuth2 Configuration (optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret
```

### Database Configuration

The PostgreSQL database is configured with:

- Database: `issuetracker`
- Username: `issuetracker`
- Password: `issuetracker_secret`
- Port: `5432`

Data is persisted in a Docker volume named `postgres_data`.

## Development

### Rebuild Services

After making code changes, rebuild the affected service:

```bash
# Rebuild backend
docker-compose up -d --build backend

# Rebuild frontend
docker-compose up -d --build frontend

# Rebuild all
docker-compose up -d --build
```

### Access Container Shell

```bash
# Backend container
docker-compose exec backend sh

# Database container
docker-compose exec postgres psql -U issuetracker -d issuetracker
```

## Architecture

The Docker setup consists of three services:

1. **PostgreSQL Database** (`postgres`)
   - Image: `postgres:15-alpine`
   - Port: 5432
   - Volume: `postgres_data`

2. **Spring Boot Backend** (`backend`)
   - Built from: `./backend/Dockerfile`
   - Port: 8080
   - Depends on: PostgreSQL
   - Health check enabled

3. **Angular Frontend** (`frontend`)
   - Built from: `./IssueTracker/Dockerfile`
   - Port: 80
   - Uses Nginx as web server
   - Proxies `/api` and `/ws` requests to backend
   - Depends on: Backend

## WebSocket Support

The frontend is configured to proxy WebSocket connections (`/ws`) to the backend. This enables real-time updates across all connected clients.

## Production Deployment

For production deployment:

1. **Change default credentials** in `docker-compose.yml`
2. **Generate a secure JWT secret** (256-bit key)
3. **Configure OAuth2** providers (optional)
4. **Use HTTPS** with a reverse proxy (nginx/traefik)
5. **Set proper CORS origins**
6. **Enable monitoring** and logging

## Troubleshooting

### Backend won't start

- Check if PostgreSQL is healthy: `docker-compose ps`
- View backend logs: `docker-compose logs backend`
- Verify database connection settings

### Frontend can't connect to backend

- Check CORS configuration in backend
- Verify nginx proxy settings in `IssueTracker/nginx.conf`
- Check if backend is healthy: `docker-compose ps`

### Database connection refused

- Ensure PostgreSQL container is running
- Check database credentials
- Wait for PostgreSQL to be fully initialized (first start takes longer)

### WebSocket connection fails

- Check nginx WebSocket proxy configuration
- Verify backend WebSocket endpoint is working: `http://localhost:8080/ws`
- Check browser console for connection errors
