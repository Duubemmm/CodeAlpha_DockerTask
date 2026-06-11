# CodeAlpha_WebServerDocker

A full-stack Todo web application containerized with Docker, demonstrating Docker containerization basics, container lifecycle management, health monitoring, and deployment best practices.

## Tech Stack
- **Frontend**: React (served by nginx)
- **Backend**: Node.js + Express
- **Database**: MongoDB
- **Containerization**: Docker + Docker Compose

## Project Structure

react-express-mongodb/
├── frontend/          # React app (multi-stage Docker build)
│   └── Dockerfile
├── backend/           # Express API
│   └── Dockerfile
├── compose.yaml       # Docker Compose orchestration
├── .env               # Environment variables (not committed)
└── .env.example       # Example env file for reference

## Prerequisites
- Docker Desktop / Docker Engine
- Docker Compose

## Getting Started

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/CodeAlpha_WebServerDocker
cd CodeAlpha_WebServerDocker
```

2. Create your environment file:
```bash
cp .env.example .env
```

3. Start all services:
```bash
docker compose up --build
```

4. Open your browser at `http://localhost`

## Docker Concepts Demonstrated

**Multi-stage builds** — The frontend Dockerfile uses a Node build stage to compile React, then copies only the static output into a lightweight nginx image, reducing image size from ~1GB to ~94MB.

**Layer caching** — Dependencies are installed before source code is copied, so `npm ci` only reruns when `package.json` changes.

**Health checks** — MongoDB has a health check using `mongosh --eval "db.adminCommand('ping')"`. The backend waits for `service_healthy` before starting, eliminating race conditions.

**Named volumes** — MongoDB data is stored in a named volume (`mongo_data`) so data persists across container restarts.

**Environment variables** — Secrets and config are injected at runtime via `.env`, never hardcoded in the image.

**Docker networking** — Services communicate via Docker's internal DNS. The backend reaches MongoDB at `mongodb://mongo:27017` using the service name as hostname.

## Useful Commands

```bash
# Start in background
docker compose up -d

# View logs
docker compose logs -f

# Check container health
docker compose ps
docker inspect mongo | grep -A 5 '"Health"'

# Monitor resource usage
docker stats

# Stop and remove containers
docker compose down

# Stop and remove containers + volumes (clears database)
docker compose down -v
```

## Container Lifecycle

| Command | Effect |
|---|---|
| `docker compose up` | Create and start all containers |
| `docker compose stop` | Stop containers (preserves state) |
| `docker compose start` | Restart stopped containers |
| `docker compose down` | Stop and remove containers |
| `docker compose down -v` | Remove containers and volumes |