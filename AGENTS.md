# AGENTS.md

Guidance for AI coding agents working in this repository.

## Repository overview

This is a **private writing-collaboration workspace**, not a software application. The tracked content is primarily:

- `CLAUDE.md` — project instructions for the writing assistant (persona, style rules, coding philosophy)
- Story text files (`.txt`) — fictional narrative drafts added by the author as needed

There are **no** package managers, build tools, test runners, linters, Docker services, or deployable applications in this repo.

## Cursor Cloud specific instructions

### Services

| Service | Required? | Notes |
|---------|-----------|-------|
| Git | Optional | Version control only |
| Text editor / shell | Yes | For reading and editing `.md` / `.txt` files |

No servers, databases, or background processes need to be started for normal work in this repository.

### Lint / test / build / run

| Task | Status |
|------|--------|
| Lint | Not configured — no ESLint, Prettier, Ruff, etc. |
| Test | Not configured — no test framework or test files |
| Build | Not applicable — nothing to compile or bundle |
| Dev server | Not applicable — no web app or API |

### Typical agent workflow

1. Read `CLAUDE.md` for author preferences and writing/coding rules.
2. Create or edit story files as plain `.txt` in the repo root (or paths the author specifies).
3. Use git for version control when committing changes.

### Environment validation

To confirm the workspace is functional without modifying tracked files:

```bash
test -f CLAUDE.md && echo "CLAUDE.md present"
git status
git log -1 --oneline
```

### Gotchas

- Do not assume Node, Python, Rust, or other language toolchains are required unless new code is added to the repo.
- Historical git history may reference deleted story files; only `CLAUDE.md` is currently tracked on `main`.
