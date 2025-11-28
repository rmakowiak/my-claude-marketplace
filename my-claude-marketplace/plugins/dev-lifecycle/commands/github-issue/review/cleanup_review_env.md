# Cleanup Review Environment

Shutdown and cleanup the review environment Docker containers.

## Instructions

### 1. Stop Review Containers

- Stop and remove containers: `pnpm docker-compose:down`
- OPTIONAL: Remove volumes if needed: `pnpm docker-compose:down -- -v`

### 2. Verify Cleanup

- Check that containers are stopped: `pnpm docker-compose:ps`
- Confirm ports are freed:
  - Port 3501 (API): `lsof -ti:3501` should return nothing
  - Port 3500 (UI): `lsof -ti:3500` should return nothing

### 3. Optional: Clean Build Cache

- If you want to clean up Docker build cache (saves space):
  - `docker builder prune -f`

## Notes

- Use `pnpm docker-compose:down` instead of docker compose commands directly
- Available commands: docker-compose:up, docker-compose:down, docker-compose:logs, docker-compose:restart, docker-compose:ps
- This stops both API and UI review containers
- Does not affect the main development environment (ports 3000/3001)
- Volumes are preserved by default (use `-- -v` flag to remove)
- Build cache is preserved by default (use builder prune to clean)
