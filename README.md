# docker-compose-git-worktree

Isolated Docker Compose setups per git worktree. Run every branch simultaneously without port conflicts.

## Why

Git worktrees let you work on multiple branches in parallel. But `docker compose up` in two worktrees fights over the same ports, container names, and volumes. This fixes that.

## How

- `docker-compose.yml` uses env vars for all host ports (`${DJANGO_PORT:-8000}:8000`)
- No hardcoded `container_name` — lets Compose namespace everything via `COMPOSE_PROJECT_NAME`
- `worktree.sh` creates worktrees with auto-generated `.env` (unique ports derived from branch name)

## Usage

```bash
./worktree.sh new feature-auth    # create worktree + generate .env with unique ports
./worktree.sh list                # show all worktrees and their ports
./worktree.sh destroy feature-auth # tear down containers, volumes, and worktree
```
