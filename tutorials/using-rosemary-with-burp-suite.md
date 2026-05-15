# Using Rosemary with Burp Suite

### Overview

This tutorial shows how to intercept and manipulate HTTP/HTTPS traffic from an internal network through a Rosemary agent using Burp Suite as the upstream proxy.

***

### What You Need

| Component  | Requirement                                      |
| ---------- | ------------------------------------------------ |
| Rosemary   | Server running with at least one agent connected |
| Burp Suite | Community or Pro edition                         |
| Target     | Internal web application reachable by the agent  |

***

### Step 1: Start a SOCKS5 Proxy Through the Agent

In the Rosemary terminal or web CLI:

```
rosemary> socks agent-1 1080
```

Verify it is running:

```
rosemary> socks list
```

You should see the proxy listed on port 1080.

***

### Step 2: Configure Burp Suite to Use the SOCKS5 Proxy

Open Burp Suite and go to:

```
Settings > Network > Connections > SOCKS Proxy
```

Fill in:

| Field            | Value     |
| ---------------- | --------- |
| SOCKS Proxy host | 127.0.0.1 |
| SOCKS Proxy port | 1080      |
| SOCKS Version    | 5         |

Enable **Use SOCKS proxy** and make sure **Do DNS lookups over SOCKS** is checked so internal hostnames resolve through the agent.

***

### Step 3: Configure Your Browser to Use Burp

Set your browser proxy to Burp Suite as usual:

| Setting    | Value     |
| ---------- | --------- |
| HTTP Proxy | 127.0.0.1 |
| Port       | 8080      |

The traffic flow will be:

```
Browser -> Burp Suite (8080) -> SOCKS5 (1080) -> Rosemary Agent -> Internal Target
```

***

### Step 4: Install the Burp CA Certificate

If you are intercepting HTTPS, install the Burp CA in your browser:

1. Browse to `http://burpsuite` while the browser proxy points to Burp
2. Download the CA certificate
3. Install it in your browser as a trusted authority

Burp will now decrypt and re-encrypt HTTPS traffic from the internal application.

***

### Step 5: Browse the Internal Application

Navigate to the internal target in your browser:

```
http://192.168.1.10
http://internal-app.local
```

You will see the requests appearing in the Burp Proxy HTTP history tab, fully intercepted and ready for inspection or modification.

***

### Step 6: Use Burp Scanner or Repeater

With traffic flowing through Burp you can:

* Intercept requests and modify parameters before they reach the internal server
* Send to Repeater to manually replay and tamper with requests
* Send to Intruder for fuzzing internal endpoints
* Run Active Scan (Pro) against the internal application without touching the internal network directly

***

### Optional: Port Forward Instead of SOCKS

If you only need to reach one specific internal service, a port forward is simpler and faster than SOCKS:

```
rosemary> forward add 9090 agent-1 192.168.1.10 80
```

Then point Burp's target scope to `localhost:9090` and browse directly without needing SOCKS configured at all.

***

### Troubleshooting

| Problem                                             | Solution                                                                                                 |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Burp shows connection errors                        | Confirm the SOCKS proxy is still listed in `socks list`. If it stopped, restart it.                      |
| HTTPS sites show certificate warnings               | The Burp CA is not installed or not trusted. Repeat Step 4.                                              |
| Internal hostnames do not resolve                   | Make sure **Do DNS lookups over SOCKS** is enabled in Burp settings so DNS queries go through the agent. |
| Burp conflicts with Rosemary dashboard on port 8080 | Change the Rosemary dashboard port: `rosemary> port 9090`                                                |
