# REST API Automation

***

_Intermediate · 25 minutes_

Drive Rosemary from scripts and CI pipelines instead of the REPL. This tutorial covers obtaining a token, scoping it, and writing small automations: auto-tagging agents, opening forwards on connect, and spinning up SOCKS5 on demand.

***

### Prerequisites

* A running Rosemary server (REST API on `1024/tcp`)
* The server key (`-key` value or the auto-generated one printed on first run)
* `curl` and `jq`

***

### Step 1 - Mint a Token

Authenticate once with the server key to get a `tun_` token. Treat the key like a root password; the token is what your scripts should carry.

```bash
SERVER=http://operator.local:1024
KEY="xK9mP2qL...base64...=="

TOKEN=$(curl -s -X POST $SERVER/api/v1/auth \
  -H "Content-Type: application/json" \
  -d "{\"key\":\"$KEY\"}" | jq -r .token)

echo "$TOKEN"
# tun_2f1c...
```

Export it for the rest of the session:

```bash
export ROSEMARY_TOKEN=$TOKEN
export ROSEMARY=http://operator.local:1024
```

***

### Step 2 - Create a Scoped, Time-Boxed Token

The bootstrap token from `/auth` has full access. For automation, mint a narrower one. `read` is enough for inventory scripts; `write` is needed for forwards and SOCKS5; `admin` is needed for token/settings management.

```bash
curl -s -X POST $ROSEMARY/api/v1/tokens \
  -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"scope":"write","ttl_minutes":480}' | jq
```

Response:

```json
{
  "token": "tun_a1b2c3...",
  "scope": "write",
  "expires_at": "2026-05-15T16:00:00Z"
}
```

Store the new token in your CI secret store; revoke with `DELETE /api/v1/tokens` when the job ends.

***

### Step 3 - Inventory: Agents and Their Subnets

```bash
curl -s -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  $ROSEMARY/api/v1/agents \
  | jq -r '.[] | "\(.id)\t\(.os)\t\(.subnets | join(","))"'
```

Useful one-liner — list every agent that owns a specific subnet:

```bash
curl -s -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  $ROSEMARY/api/v1/agents \
  | jq -r '.[] | select(.subnets[] | contains("10.10.")) | .id'
```

***

### Step 4 - Auto-Tag New Agents

Poll `/agents`, tag anything that connects from a known network. Drop this into a 10-second loop or a systemd timer.

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${ROSEMARY:?}" "${ROSEMARY_TOKEN:?}"

tag_if() {
  local id=$1 tag=$2
  curl -sf -X POST "$ROSEMARY/api/v1/agents/$id/tag" \
    -H "Authorization: Bearer $ROSEMARY_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"tag\":\"$tag\"}" >/dev/null
}

curl -s -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  "$ROSEMARY/api/v1/agents" \
| jq -c '.[] | {id, subnets}' \
| while read -r row; do
    id=$(jq -r .id <<<"$row")
    if jq -e '.subnets[] | startswith("10.10.")' <<<"$row" >/dev/null; then
      tag_if "$id" "htb-lab"
    elif jq -e '.subnets[] | startswith("192.168.1.")' <<<"$row" >/dev/null; then
      tag_if "$id" "home-lab"
    fi
  done
```

***

### Step 5 - Open Forwards on Agent Connect

Open a TCP forward to an internal RDP host the moment a Windows agent on the right subnet appears:

```bash
curl -s -X POST $ROSEMARY/api/v1/forwards \
  -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "add",
    "agent_id": "agent-2",
    "local_port": 13389,
    "target_host": "192.168.10.50",
    "target_port": 3389
  }' | jq
```

Idempotent variant — check before adding:

```bash
exists=$(curl -s -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  $ROSEMARY/api/v1/forwards \
  | jq --arg p 13389 '[.[] | select(.local_port == ($p|tonumber))] | length')

if [ "$exists" = "0" ]; then
  curl -s -X POST $ROSEMARY/api/v1/forwards ... # as above
fi
```

***

### Step 6 - Spin Up SOCKS5 On Demand

```bash
curl -s -X POST $ROSEMARY/api/v1/socks \
  -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"agent_id":"agent-1","port":1080,"username":"op","password":"s3cret"}' | jq
```

Tear it down when the job finishes:

```bash
curl -s -X DELETE "$ROSEMARY/api/v1/socks?id=socks-abc12345" \
  -H "Authorization: Bearer $ROSEMARY_TOKEN"
```

***

### Step 7 - Fall Back to the CLI Endpoint

Anything the REPL can do, `/api/v1/cli` can do. Useful for commands that don't have a dedicated REST endpoint yet.

```bash
curl -s -X POST $ROSEMARY/api/v1/cli \
  -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"discover agent-1 10.10.10.0/24"}' | jq
```

***

### Step 8 - Dial a Bind-Mode Agent

When the agent is in bind mode (see [Bind Mode Deployment](bind-mode.md)), the server has to initiate the connection:

```bash
curl -s -X POST $ROSEMARY/api/v1/connect-bind \
  -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"address":"203.0.113.7:2048"}' | jq
```

***

### Step 9 - Watch State in Real Time

For live updates instead of polling, the dashboard channel is available:

```
GET /api/dashboard-data            Snapshot of current state
WS  /api/dashboard-ws              Push stream of agent/forward/route events
```

These use the dashboard session cookie rather than a Bearer token. Useful from a browser extension or an Electron operator console; less useful from a headless script.

***

### A Minimal Python Wrapper

```python
import os, requests

class Rosemary:
    def __init__(self, base, token):
        self.base, self.h = base, {"Authorization": f"Bearer {token}"}

    def agents(self):
        return requests.get(f"{self.base}/api/v1/agents", headers=self.h).json()

    def add_forward(self, agent_id, lport, host, port, proto="tcp"):
        return requests.post(f"{self.base}/api/v1/forwards", headers=self.h, json={
            "action": "add", "agent_id": agent_id,
            "local_port": lport, "target_host": host,
            "target_port": port, "protocol": proto,
        }).json()

    def start_socks(self, agent_id, port=1080, user=None, password=None):
        body = {"agent_id": agent_id, "port": port}
        if user:     body["username"] = user
        if password: body["password"] = password
        return requests.post(f"{self.base}/api/v1/socks", headers=self.h, json=body).json()

r = Rosemary(os.environ["ROSEMARY"], os.environ["ROSEMARY_TOKEN"])
for a in r.agents():
    print(a["id"], a["subnets"])
```

***

### Key Points

* Always derive a scoped, short-TTL token for automation — don't bake the server key into scripts
* `/api/v1/cli` is the escape hatch for any REPL command without a dedicated endpoint
* The dashboard WebSocket is the right tool when you need push instead of polling
* All write endpoints are idempotent enough to safely re-run on connect events
