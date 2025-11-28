# Review Environment Quick Start

## TL;DR

```bash
# Run automated review
/issue:review 79                    # With issue number
/issue:review                       # Auto-extract from branch

# Manual control
docker compose -f docker-compose.yml up -d --build    # Start
docker compose -f docker-compose.yml ps               # Status
docker compose -f docker-compose.yml logs -f          # Logs
docker compose -f docker-compose.yml down             # Stop
```

## Ports

| Service | Dev | Review |
|---------|-----|--------|
| API     | 3001 | 3501 |
| UI      | 3000 | 3500 |

## URLs

- Review UI: http://localhost:3500
- Review API: http://localhost:3501
- Health Check: http://localhost:3501/health

## Branch Format

```
<issue_number>/<issue_type>-<slug>

Examples:
79/feat-conversation-history
123/fix-auth-bug
456/chore-update-deps
```

## Common Commands

**Check if review env is running:**
```bash
docker compose -f docker-compose.yml ps
```

**View API logs:**
```bash
docker compose -f docker-compose.yml logs -f api-review
```

**View UI logs:**
```bash
docker compose -f docker-compose.yml logs -f ui-review
```

**Restart a service:**
```bash
docker compose -f docker-compose.yml restart api-review
```

**Rebuild after dependency changes:**
```bash
docker compose -f docker-compose.yml up -d --build
```

**Clean everything:**
```bash
docker compose -f docker-compose.yml down -v
docker builder prune -f
```

## Troubleshooting

**Port in use:**
```bash
lsof -ti:3500 3501 | xargs kill -9
```

**Service not starting:**
```bash
docker compose -f docker-compose.yml logs api-review
```

**Changes not reflecting:**
```bash
docker compose -f docker-compose.yml restart api-review ui-review
```

**Start fresh:**
```bash
docker compose -f docker-compose.yml down -v
docker compose -f docker-compose.yml up -d --build
```

## Environment

Make sure `.env` exists with:
```env
LLM_API_KEY=your-key
LLM_PROVIDER=openai
```

## Output

Review creates directory:
```
agents/<run_id>/review_img/
├── 01_description.png
├── 02_description.png
└── ...
```

And outputs JSON:
```json
{
  "success": true/false,
  "review_summary": "...",
  "review_issues": [...],
  "screenshots": [...]
}
```

## See Also

- `README.md` - Comprehensive documentation
- `prepare_review_env.md` - Setup script details
- `cleanup_review_env.md` - Teardown script details
- `/REVIEW_SETUP.md` - Full migration guide
