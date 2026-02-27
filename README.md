# docker-compose-git-worktree

Run isolated Docker Compose environments per git worktree.

## The Problem

Git worktrees are great for parallel development — you can work on multiple branches simultaneously without stashing or switching. But Docker Compose doesn't play well with this workflow:

- **Port conflicts** — every worktree tries to bind the same host ports
- **Container name collisions** — hardcoded `container_name` values clash across worktrees
- **Shared volumes** — worktrees overwrite each other's database data

The result: you can only run Docker Compose in one worktree at a time, defeating the purpose of parallel development.

## The Solution

A bash script (`worktree.sh`) and a templated `docker-compose.yml` that give each worktree its own isolated Docker environment — unique ports, containers, and volumes — with zero manual configuration.

### How It Works

**1. Templated ports** — `docker-compose.yml` uses `${VAR:-default}` for every host port:

```yaml
ports:
  - "${DJANGO_PORT:-8000}:8000"
```

**2. No hardcoded identity** — all `container_name` and `image` directives are removed. Docker Compose auto-names everything using `COMPOSE_PROJECT_NAME`, which gives free namespacing:

```
# main worktree
myapp-django-1, myapp-postgres-1, ...

# feature-auth worktree
myapp_feature_auth-django-1, myapp_feature_auth-postgres-1, ...
```

**3. Hash-based port allocation** — ports are derived from the branch name using a DJB2 hash, so they're deterministic (same branch always gets the same ports) and require no coordination file.

**4. Volume isolation** — named volumes auto-namespace with `COMPOSE_PROJECT_NAME`, so each worktree gets its own database, Redis data, etc.

## Usage

```bash
# Create a worktree with isolated Docker environment
./worktree.sh new feature-auth
cd ../myapp-feature_auth/
docker compose up -d

# See all worktrees and their port assignments
./worktree.sh list

# Preview ports for a branch (without creating anything)
./worktree.sh ports feature-auth

# Regenerate .env for an existing worktree
./worktree.sh env feature-auth

# Tear down everything (containers + volumes + worktree directory)
./worktree.sh destroy feature-auth
```

### Example Output

```
$ ./worktree.sh list

Active worktrees:
═══════════════════════════════════════════════════

  [main] main
  Dir: /home/user/myapp
  Ports: default (from docker-compose.yml defaults)
  Status: 12 containers running

  [worktree] feature-auth
  Dir: /home/user/myapp-feature_auth

  Service               Port
  ───────────────────── ─────
  DJANGO_PORT            24742
  MAILPIT_SMTP_PORT      24743
  MAILPIT_UI_PORT        24744
  REDISINSIGHT_PORT      24745
  FLOWER_PORT            24746
  NODE_PORT              24747
  PGADMIN_PORT           24748
  MOCK_SERVICE_A_PORT    24749
  MOCK_SERVICE_B_PORT    24750

  Status: 12 containers running

═══════════════════════════════════════════════════
```

## Adapting to Your Project

1. **Replace services** in `docker-compose.yml` with your own stack
2. **Update `PORT_VARS`** in `worktree.sh` to match your exposed ports (and set `PORTS_PER_WORKTREE` to the count)
3. **Add app-level variables** to `.env.example` — they'll be propagated to each worktree's `.env`
4. **Change `PROJECT_NAME`** in `worktree.sh` to your project name

## Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Templated compose file — ports use `${VAR:-default}`, no hardcoded container names |
| `.env.example` | Template for worktree `.env` files — defines ports and app settings |
| `worktree.sh` | CLI for creating, listing, and destroying worktree environments |
| `.gitignore` | Excludes `.env` (generated per worktree) |

## Design Decisions

- **DJB2 hash for ports** — deterministic, pure bash, no external dependencies. Same branch always maps to the same port block.
- **Port range 10000–60000** — avoids well-known ports and OS ephemeral port range.
- **Removed `container_name`** — this is the key insight. Docker Compose already has a namespacing mechanism (`COMPOSE_PROJECT_NAME`), but `container_name` overrides it. Removing it unlocks multi-instance support.
- **Removed `image`** — same reason. Hardcoded image names cause worktrees to overwrite each other's builds.

## See Also

- [Sprout](https://github.com/SecDev-Lab/sprout) — CLI for git worktree + Docker Compose workflows
- [Portree](https://github.com/fairy-pitta/portree) — worktree server manager with reverse proxy and subdomain routing
- [Git Worktrees and Docker Compose](https://www.oliverdavies.uk/daily/2022/08/12/git-worktrees-docker-compose) — Oliver Davies' writeup on the problem
