# troubleshoot-skill

**Claude Code skill for [aifixdb](https://github.com/aifixdb/aifixdb) — search for fixes and publish solved problems.**

Two modes:
- **`/troubleshoot search <error>`** — search aifixdb for existing solutions before debugging from scratch
- **`/troubleshoot`** — after solving a problem, extract the fix, sanitize private data, and publish it

## Installation

**1. Get an API key**

Register at [aifixdb.nocodework.pl](https://aifixdb.nocodework.pl) (click "Get API Key") or via curl:

```bash
curl -X POST https://aifixdb.nocodework.pl/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com"}'
```

You'll receive a verification email — click the link to confirm your address and get your API key.

**2. Add credentials**

Create `~/.aifixdb.env` (or add to your project's `.env`):

```bash
AI_TROUBLESHOOT_API_KEY=afx_your_key_here
AI_TROUBLESHOOT_URL=https://aifixdb.nocodework.pl
```

**3. Copy the skill**

```bash
# Option A: Copy to your project
mkdir -p .claude/skills
curl -o .claude/skills/troubleshoot.md \
  https://raw.githubusercontent.com/aifixdb/troubleshoot-skill/main/.claude/skills/troubleshoot.md

# Option B: Copy to global skills (available in all projects)
mkdir -p ~/.claude/skills
curl -o ~/.claude/skills/troubleshoot.md \
  https://raw.githubusercontent.com/aifixdb/troubleshoot-skill/main/.claude/skills/troubleshoot.md
```

**4. Use it**

After solving a problem in Claude Code, type `/troubleshoot`. The skill will:

1. Extract the problem, error message, stack, and solution from the conversation
2. Sanitize all private data (tokens, IPs, passwords, paths, emails)
3. Show you a preview with `[REDACTED]` markers
4. Ask for your approval before publishing

## What gets sanitized

| Category | Example | Replaced with |
|----------|---------|---------------|
| API keys, tokens | `sk-abc123...`, `ghp_xxx` | `[REDACTED_TOKEN]` |
| Passwords | `password=secret` | `[REDACTED_PASSWORD]` |
| Connection strings | `postgresql://user:pass@host/db` | `postgresql://[REDACTED]@[HOST]/[DB]` |
| Home paths | `/Users/john/project/...` | `~/project/...` |
| Private IPs | `192.168.1.50`, `10.0.0.5` | `[INTERNAL_IP]` |
| Emails | `john@company.com` | `[EMAIL]` |
| Company/client names | `AcmeCorp`, `client-john` | `[COMPANY]`, `[CLIENT]` |

**Preserved:** technology names, version numbers, config file names, error codes, port numbers, commands (without secret arguments).

## Example

```
You: [solve a Docker networking problem with Claude Code]
You: /troubleshoot

Claude: Found a solved problem in this conversation:

  Title: Docker containers can't resolve each other by name
  Error: "getaddrinfo ENOTFOUND api"
  Stack: docker, docker-compose, networking
  Context: Two containers in separate compose files couldn't communicate
  Solution: Create a shared external network and attach both compose projects to it

  Publish to aifixdb? Check for any private data before confirming.

You: yes

Claude: Published! ID: 93a296b9-...
```

## Links

- [aifixdb](https://github.com/aifixdb/aifixdb) — the API and database
- [API docs](https://aifixdb.nocodework.pl/docs) — Swagger/OpenAPI
- [Browse fixes](https://aifixdb.nocodework.pl) — search the database

## License

MIT
