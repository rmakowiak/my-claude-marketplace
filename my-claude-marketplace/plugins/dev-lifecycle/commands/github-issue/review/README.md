# Issue Review Environment

This directory contains scripts for setting up and managing an isolated review environment using Docker Compose.

## Overview

The review environment runs the application on separate ports from development:
- **API Review Port**: 3501 (vs dev port 3001)
- **UI Review Port**: 3500 (vs dev port 3000)

This allows you to:
- Review changes in isolation without affecting your dev environment
- Run automated reviews with screenshots
- Test features on specific branches

## Architecture

### Docker Compose Setup
- `docker-compose.review.yml` - Orchestrates both API and UI services
- `Dockerfile.review.api` - API container configuration
- `Dockerfile.review.ui` - UI container configuration

### Package Scripts
Both API and UI have `dev:review` scripts that run on review ports:
- `apps/api/package.json` - `dev:review` runs on port 3501
- `apps/ui/package.json` - `dev:review` runs on port 3500

## Usage

### Manual Control

**Start review environment:**
```bash
docker compose -f docker-compose.yml up -d --build
```

**Check status:**
```bash
docker compose -f docker-compose.yml ps
```

**View logs:**
```bash
docker compose -f docker-compose.yml logs -f
```

**Stop environment:**
```bash
docker compose -f docker-compose.yml down
```

**Stop and remove volumes:**
```bash
docker compose -f docker-compose.yml down -v
```

### Automated Review

The `issue:review` command automatically manages the environment:

**With issue number:**
```bash
/issue:review 79
```

**Auto-extract from branch:**
```bash
# On branch 79/feat-conversation-history
/issue:review
```

## Scripts

### prepare_review_env.md
- Checks for running containers
- Builds and starts Docker Compose services
- Waits for services to be healthy
- Verifies API and UI are accessible

### cleanup_review_env.md
- Stops and removes containers
- Verifies ports are freed
- Optional: Clean build cache

## Environment Variables

### API (Port 3501)
```env
NODE_ENV=development
PORT=3501
API_URL=http://localhost:3501
UI_URL=http://localhost:3500
```

### UI (Port 3500)
```env
NODE_ENV=development
PORT=3500
NEXT_PUBLIC_API_URL=http://localhost:3501
```

## Volume Mounts

Both services mount source code for hot-reload:
- `./apps/api` → `/app/apps/api`
- `./apps/ui` → `/app/apps/ui`
- `./packages` → `/app/packages`

Node modules are kept in the container for performance.

## Troubleshooting

**Port already in use:**
```bash
# Check what's using the port
lsof -ti:3500
lsof -ti:3501

# Kill the process
kill -9 $(lsof -ti:3500)
kill -9 $(lsof -ti:3501)
```

**Containers won't start:**
```bash
# Check logs
docker compose -f docker-compose.yml logs

# Rebuild from scratch
docker compose -f docker-compose.yml down -v
docker compose -f docker-compose.yml up -d --build
```

**Changes not reflected:**
```bash
# Restart specific service
docker compose -f docker-compose.yml restart api-review
docker compose -f docker-compose.yml restart ui-review
```

## Development Notes

- Hot reload is enabled for both services
- Containers persist until explicitly stopped
- Separate from dev environment (ports 3000/3001)
- Build cache is preserved between runs
- Use `.dockerignore` to optimize build context

## File Structure

```
.
├── docker-compose.review.yml       # Main orchestration
├── Dockerfile.review.api           # API container
├── Dockerfile.review.ui            # UI container
├── .dockerignore                   # Build context optimization
└── .claude/commands/issue/review/
    ├── README.md                   # This file
    ├── prepare_review_env.md       # Startup script
    └── cleanup_review_env.md       # Shutdown script
```
