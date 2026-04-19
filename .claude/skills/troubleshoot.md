---
name: troubleshoot
description: Search aifixdb for known fixes, or publish a solved problem to the database
---

This skill has two modes:

- `/troubleshoot` (no args) — publish a solved problem from this conversation
- `/troubleshoot search <error or description>` — search aifixdb for existing fixes

---

## MODE: SEARCH (`/troubleshoot search ...`)

When the user provides a search query, search aifixdb for existing solutions.

Extract from the query:
- **error_text** — the error message or description
- **stack** — technology tags if mentioned (docker, n8n, postgresql, etc.)

Run:
```bash
curl -s -X POST "https://aifixdb.nocodework.pl/api/v1/problems/search" \
  -H "Content-Type: application/json" \
  -d '{"error_text": "<error>", "stack": [<tags>], "limit": 5}'
```

Display results: title, solution, stack, votes. If no results, say "No fixes found in aifixdb. Let's debug this from scratch."

If the user is currently debugging an error in this conversation, also search automatically before attempting to solve — the fix might already exist.

---

## MODE: PUBLISH (`/troubleshoot` with no args)

Analyze the current conversation and find a solved technical problem.

### Step 1: Extract data
1. **title** — short problem title (max 300 chars, English)
2. **error_message** — original error (full text)
3. **stack** — technology tags (e.g. ["n8n", "docker", "postgresql"])
4. **context** — what the user was doing when the problem occurred
5. **solution** — what worked (concrete steps)
6. **environment** — OS, tool versions (if known)

### Step 2: SANITIZE (CRITICAL — do BEFORE showing preview)
Review EVERY field and remove/replace:
- Tokens, API keys, passwords, secrets → `[REDACTED_TOKEN]`, `[REDACTED_PASSWORD]`
- Connection strings → `postgresql://[REDACTED]@[HOST]/[DB]`
- Home paths `/Users/xxx/` or `/home/xxx/` → `~/`
- Private IP addresses (10.x, 172.16-31.x, 192.168.x) → `[INTERNAL_IP]`
- Public server IPs → `[SERVER_IP]`
- Emails → `[EMAIL]`
- Private/company domains → `[PRIVATE_DOMAIN]`
- Company names, client names, internal project names → `[CLIENT]`, `[COMPANY]`
- Usernames → `[USER]`
- SSH keys, certificates → `[SSH_KEY_PATH]`, `[CERT_PATH]`
- UUIDs that identify specific deployments → `[DEPLOY_UUID]`
- Tailscale IPs → `[VPN_IP]`

Check these regex patterns:
- AWS keys: `AKIA[0-9A-Z]{16}`
- GitHub tokens: `gh[ps]_[A-Za-z0-9_]{36,}`
- JWT: `eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+`
- Bearer tokens: `Bearer\s+[A-Za-z0-9._-]+`
- Connection strings: `(postgresql|mysql|mongodb|redis)://[^\s]+`
- Emails: `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}`

DO NOT remove: technology names, version numbers, config file names, commands (without secret args), error codes, stack traces (after removing private paths), port numbers.

### Step 3: Assess publishability
- Is the content still useful after sanitization?
- Is it not too specific to one setup?
- If NO → tell the user: "This problem is too specific to publish." → STOP

### Step 4: Show preview
Display the formatted problem with visible `[REDACTED]` markers.
Ask: **"Publish to aifixdb? Check for any private data before confirming."**

### Step 5: Send (only after user accepts)
Use Bash to send:
```bash
curl -s -X POST "${AI_TROUBLESHOOT_URL:-https://aifixdb.nocodework.pl}/api/v1/problems" \
  -H "Authorization: Bearer ${AI_TROUBLESHOOT_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '<JSON payload>'
```

Read `AI_TROUBLESHOOT_URL` and `AI_TROUBLESHOOT_API_KEY` from the project `.env` file or from `~/.aifixdb.env`.

After sending, show the confirmation with the problem ID.
