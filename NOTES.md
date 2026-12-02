
# Block 1: Node App and Dockerfile

## Application
- Node.js and Express application.
- GET / returns message and app version.
- GET /health returns application health.
- Jest and Supertest used for testing.
- All 3 tests passed.

## Docker
- Base image: node:26.13.1-slim
- Working directory: /app
- Dependencies installed using npm ci --omit=dev.
- Application port: 3000.
- Container runs as non-root user: node.

## Docker Compose
- Application managed using Docker Compose.
- Health check configured.
- Container status: healthy.

## Docker Layer Caching
- Verified using docker compose build.
- Docker reused cached layers for WORKDIR, dependencies and source code.

## Docker Image
- Image: cicd-demo-app:local
- Disk usage: 365 MB
- Content size: 87.8 MB
