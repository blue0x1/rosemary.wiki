# Internal DNS Resolution through an Agent

***

_Intermediate · 15 minutes_

Resolve internal hostnames (`dc01.corp.local`, `git.internal`, `*.svc.cluster.local`) directly from your operator machine, with no `/etc/hosts` edits and no manual `dig @internal-dns`. Rosemary intercepts DNS on the server and fans queries out to connected agents.

***

### How It Works

When the server boots it installs an iptables / WinDivert / PF rule that redirects all outbound DNS traffic from your machine to the Rosemary DNS proxy on port `5300`:

```
OUTPUT -d <agent-subnet> -p udp --dport 53 -j REDIRECT --to-port 5300
```

The proxy then:

1. Fans the query out to **every connected agent in parallel** over the QUIC channel (`dns_request` message).
2. Returns the **first successful answer**.
3. Falls back to the server's saved system resolvers and to `8.8.8.8` / `1.1.1.1` if no agent has an answer.

The agent itself resolves with its own system resolver first, then public fallbacks. So if `agent-2` is joined to the internal AD domain, it will see and return `dc01.corp.local`; if it is a generic Linux box on the same VLAN, it will use `/etc/resolv.conf`.

***

### Prerequisites

* Rosemary server running with at least one agent connected
* The agent host can already resolve the internal name on its own (test on the agent first with `nslookup dc01.corp.local`)
* No conflicting local DNS server bound to `127.0.0.53:53` if you are using `systemd-resolved` (see Troubleshooting below)

***

### Step 1 - Confirm the DNS Proxy Is Up

On the server REPL:

```
rosemary> settings
```

Look for `dns_port: 5300`. To change it (useful when port 53 is occupied by a stub resolver):

```
rosemary> dns-port 5301
```

***

### Step 2 - Resolve an Internal Name from the Operator

Once an agent is connected, just use any standard tool. No proxy settings, no `--resolver` flag.

```bash
dig dc01.corp.local
```

```
;; ANSWER SECTION:
dc01.corp.local.   60   IN   A   192.168.10.10
```

```bash
host fileserver.corp.local
ping intranet.local
ssh admin@gitlab.corp.local
```

All of these go through the same path:

```
operator → :5300 (Rosemary DNS proxy) → QUIC → agent → agent's system resolver
```

***

### Step 3 - Verify Which Agent Answered

Run a few queries with the dashboard or REPL open. The proxy logs which agent supplied each answer:

```
rosemary> tail dns
```

```
[dns] dc01.corp.local         A     192.168.10.10   answered by agent-2 (3ms)
[dns] svc.cluster.local       A     10.96.0.1       answered by agent-4 (8ms)
[dns] example.com             A     93.184.216.34   answered by fallback (8.8.8.8) (22ms)
```

Useful when you have multiple agents on different internal networks and want to know which side resolved a name.

***

### Step 4 - Multiple Agents, Overlapping Names

If two agents are joined to different domains and both happen to know the same name (`gitlab.local`, for example), the **first answer wins**. The race is in milliseconds, and the loser's answer is dropped.

If you want deterministic resolution, tag the right agent and use SOCKS5 from your application instead (the SOCKS5 proxy uses *that specific agent's* resolver). For example:

```
rosemary> socks add agent-2 1080
```

```bash
curl --socks5-hostname 127.0.0.1:1080 https://gitlab.local
```

`--socks5-hostname` (note: not plain `--socks5`) makes curl ask the SOCKS server to resolve the name, which keeps the lookup on the agent side.

***

### Step 5 - Reverse DNS (PTR)

PTR lookups for tunneled subnets work the same way. From the operator:

```bash
dig -x 192.168.10.10
```

The query is intercepted, sent to the agent that owns `192.168.10.0/24`, and answered by that agent's resolver.

***

### Step 6 - Resolve via the REST API

Sometimes you want to ask a *specific* agent for a name (without hoping the race lands on the right one). Use the REPL through the REST CLI endpoint:

```bash
curl -s -X POST $ROSEMARY/api/v1/cli \
  -H "Authorization: Bearer $ROSEMARY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"resolve agent-2 dc01.corp.local"}' | jq
```

***

### Troubleshooting

**Lookups time out or return `SERVFAIL`**

The most common cause is a stub resolver on the operator machine binding to `127.0.0.53:53`. The Rosemary iptables rule only intercepts traffic to external `:53`, not to `127.0.0.53`. Either disable `systemd-resolved`'s stub:

```bash
sudo sed -i 's/^#\?DNSStubListener=.*/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

Or point `/etc/resolv.conf` at a real upstream you control and let Rosemary intercept the outbound query.

**The agent host itself can't resolve the name**

Rosemary uses the agent's resolver as the source of truth. If `nslookup dc01.corp.local` fails on the agent, it will fail through the tunnel too. Fix `/etc/resolv.conf` on the agent first (point it at the internal DNS server you care about).

**Wrong agent answers an ambiguous name**

Use the SOCKS5-per-agent pattern in Step 4, or pin a hostname explicitly:

```
rosemary> resolve-pin gitlab.local agent-2
```

***

### Key Points

* DNS goes out :53, gets redirected to the Rosemary DNS proxy on :5300, and is fanned out to every agent in parallel
* The first successful answer wins; falls back to public resolvers on miss
* `--socks5-hostname` is the deterministic way to send a lookup through a specific agent
* The agent's `/etc/resolv.conf` is the upstream — fix it there if internal names don't resolve
* On Linux operators with `systemd-resolved`, disable the stub listener or the intercept rule will be bypassed
