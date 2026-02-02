# Railway Deployment Guide

## Backend Deployment

### Environment Variables

Set these environment variables in Railway for your backend service:

```
# Database Configuration
DB_HOST=your-postgres-host.railway.app
DB_PORT=5432
DB_NAME=railway
DB_USER=postgres
DB_PASSWORD=your-database-password

# JWT Configuration
JWT_SECRET=your-jwt-secret-key-min-256-bits

# CORS Configuration
CORS_ORIGINS=https://your-frontend.railway.app,https://yourdomain.com

# Server Port (Railway sets PORT automatically)
SERVER_PORT=${PORT}
```

### Build Configuration

- **Build Command**: `mvn clean package -DskipTests`
- **Start Command**: `java -jar target/issue-tracker-api-1.0.0-SNAPSHOT.jar`
- **Dockerfile**: Use the provided `backend/Dockerfile`

## Frontend Deployment

### Environment Variables

Set this environment variable in Railway for your frontend service:

```
# Backend API URL (without trailing slash)
API_URL=https://your-backend.railway.app
```

### Build Configuration

- **Dockerfile**: Use the provided `IssueTracker/Dockerfile`
- The entrypoint script will inject the `API_URL` at runtime into `/config.json`

### How It Works

1. The Docker entrypoint script (`docker-entrypoint.sh`) creates a `config.json` file with the `API_URL` environment variable
2. The Angular app loads this config file before initialization (see `config-loader.ts`)
3. All services use `environment.apiUrl` to construct full API URLs
4. In development, `apiUrl` is empty, so requests use relative URLs with the proxy

## Local Development

For local development, the proxy configuration in `proxy.conf.json` handles API requests:

```bash
# Terminal 1 - Backend
cd backend
./mvnw spring-boot:run

# Terminal 2 - Frontend
cd IssueTracker
npm start
```

The frontend proxy will forward `/api` and `/ws` requests to `http://localhost:8080`.

## Production Deployment Steps

### 1. Deploy Backend First

1. Create a new Railway project
2. Add a PostgreSQL database
3. Deploy the backend service from the `backend` folder
4. Set all required environment variables (listed above)
5. Note the generated backend URL (e.g., `https://your-backend.railway.app`)

### 2. Deploy Frontend

1. In the same Railway project, add a new service
2. Deploy the frontend from the `IssueTracker` folder
3. Set the `API_URL` environment variable to your backend URL (without trailing slash)
4. The frontend will be available at `https://your-frontend.railway.app`

### 3. Update CORS

1. Go back to your backend service settings
2. Update the `CORS_ORIGINS` environment variable to include your frontend URL
3. Redeploy the backend if needed

## Testing

Test your deployment with these endpoints:

- **Health Check**: `GET https://your-backend.railway.app/actuator/health`
- **Sign Up**: `POST https://your-backend.railway.app/api/auth/signup`
- **Login**: `POST https://your-backend.railway.app/api/auth/login`
- **Frontend**: Open `https://your-frontend.railway.app` in your browser

## Troubleshooting

### Backend Issues

- **403 Forbidden**: Ensure you're using `/api/auth/login` not `/auth/login`
- **CORS Errors**: Check `CORS_ORIGINS` includes your frontend URL
- **Database Connection**: Verify database credentials and host

### Frontend Issues

- **API Requests Fail**: Check `API_URL` environment variable is set correctly
- **Redirect Loops**: Ensure `API_URL` doesn't have a trailing slash
- **WebSocket Connection**: WebSocket uses the same `API_URL` with `/ws` path
