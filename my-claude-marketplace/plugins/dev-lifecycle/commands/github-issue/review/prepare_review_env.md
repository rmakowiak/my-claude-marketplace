# Prepare Review Environment

Set up the review environment using Docker Compose to run API and UI on review-specific ports.

## Variables

API_PORT: 3501
UI_PORT: 3500

## Instructions

### 1. Check for Running Containers

- Check if review containers are already running: `docker compose -f docker-compose.review.yml ps`
- If containers are running, skip to step 3

### 2. Start Review Environment

- Build and start containers: `pnpm docker-compose:up`
- Wait for services to be ready:
  - Check API health: Wait until `curl -f http://localhost:3501/health` succeeds (retry up to 30 seconds)
  - Check UI availability: Wait until `curl -f http://localhost:3500` succeeds (retry up to 30 seconds)

### 3. Verify Environment

- Confirm API is running: `curl http://localhost:3501/health`
- Confirm UI is running: `curl http://localhost:3500`
- Display container status: `pnpm docker-compose:ps`

## Notes

- API runs on port 3501 externally (3001 internally in Docker)
- UI runs on port 3500 externally (3000 internally in Docker)
- Services communicate via Docker private network (app-network)
- UI connects to API at http://api:3001 (Docker hostname)
- Both services run with hot-reload enabled via volume mounts
- Use `pnpm docker-compose:logs` to view logs
- Use `pnpm docker-compose:down` to shutdown when done
