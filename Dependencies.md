# Dependencies

---

## Server (`rosemary/go.mod`)

| Package | Version | Purpose |
| --- | --- | --- |
| `github.com/chzyer/readline` | v1.5.1 | Interactive REPL with line editing and history |
| `github.com/google/uuid` | v1.6.0 | Unique connection and agent IDs |
| `github.com/gorilla/websocket` | v1.5.3 | WebSocket server and client |
| `github.com/hashicorp/yamux` | v0.1.2 | Stream multiplexing over the WebSocket connection |
| `github.com/miekg/dns` | v1.1.72 | DNS server and client for the DNS proxy |
| `golang.org/x/sys` | v0.42.0 | Linux syscalls: TPROXY, SO_ORIGINAL_DST, raw sockets |
| `golang.org/x/time` | v0.15.0 | Rate limiting for login and agent connections |

### Indirect

| Package | Version | Purpose |
| --- | --- | --- |
| `golang.org/x/mod` | v0.31.0 | Go module tooling |
| `golang.org/x/net` | v0.52.0 | Network utilities |
| `golang.org/x/sync` | v0.19.0 | Synchronization primitives |
| `golang.org/x/tools` | v0.40.0 | Go toolchain support |

---

## Agent (`agent/go.mod`)

| Package | Version | Purpose |
| --- | --- | --- |
| `github.com/anvie/port-scanner` | latest | Concurrent TCP port scanning |
| `github.com/gorilla/websocket` | v1.5.3 | WebSocket client connection to the server |
| `github.com/hashicorp/yamux` | v0.1.2 | Stream multiplexing over WebSocket |
| `github.com/miekg/dns` | v1.1.72 | DNS resolution for agent-side DNS requests |
| `golang.org/x/net` | v0.52.0 | ICMP support via `ipv4` and `ipv6` packages |

---

## Embedded Assets

| Asset | Location | Purpose |
| --- | --- | --- |
| Web dashboard | `rosemary/webroot/` | Embedded via `//go:embed`, served at runtime |
| Cytoscape.js | `rosemary/webroot/cytoscape.min.js` | Agent network graph visualization |
| WinDivert.dll | `rosemary/WinDivert.dll` | Windows kernel packet interception driver |
| WinDivert64.sys | `rosemary/WinDivert64.sys` | Windows kernel packet interception driver |