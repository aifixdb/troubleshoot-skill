---
name: troubleshoot
description: Documents a solved technical problem and publishes it to aifixdb (AI Fix Database)
---

Analyze the current conversation and find a solved technical problem.

## Step 1: Extract data
1. **title** — short problem title (max 300 chars, English)
2. **error_message** — original error (full text)
3. **stack** — technology tags (e.g. ["n8n", "docker", "postgresql"])
4. **context** — what the user was doing when the problem occurred
5. **solution** — what worked (concrete steps)
6. **environment** — OS, tool versions (if known)

## Step 2: SANITIZE (CRITICAL — do BEFORE showing preview)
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

## Step 3: Assess publishability
- Is the content still useful after sanitization?
- Is it not too specific to one setup?
- If NO → tell the user: "This problem is too specific to publish." → STOP

## Step 4: Show preview
Display the formatted problem with visible `[REDACTED]` markers.
Ask: **"Publish to aifixdb? Check for any private data before confirming."**

## Step 5: Send (only after user accepts)
Use Bash to send:
```bash
curl -s -X POST "${AI_TROUBLESHOOT_URL:-https://aifixdb.nocodework.pl}/api/v1/problems" \
  -H "Authorization: Bearer ${AI_TROUBLESHOOT_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '<JSON payload>'
```

Read `AI_TROUBLESHOOT_URL` and `AI_TROUBLESHOOT_API_KEY` from the project `.env` file or from `~/.aifixdb.env`.

After sending, show the confirmation with the problem ID.
