# Feinix OS — Networking, Distributed Agents & Remote Access Research

> **Project**: Feinix — An AI-first operating system
> **Date**: 2026-03-14

---

## Table of Contents
1. [Network Architecture Overview](#1-network-architecture-overview)
2. [The Network Agent](#2-the-network-agent)
3. [Distributed Agent Protocol (DAP)](#3-distributed-agent-protocol)
4. [Remote Agent Access](#4-remote-agent-access)
5. [Agent Discovery Across Networks](#5-agent-discovery-across-networks)
6. [Trust & Security for Remote Agents](#6-trust--security-for-remote-agents)
7. [Feinix-to-Feinix Mesh](#7-feinix-to-feinix-mesh)
8. [Cloud & Edge Integration](#8-cloud--edge-integration)

---

## 1. Network Architecture Overview

### Feinix Networking Stack

```
┌───────────────────────────────────────────────────┐
│  Applications / Agents (MCP tool calls)            │
├───────────────────────────────────────────────────┤
│  Network Agent (MCP Server)                        │
│  ┌───────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ DNS       │ │ HTTP/    │ │ Distributed      │ │
│  │ Resolver  │ │ WebSocket│ │ Agent Protocol   │ │
│  └───────────┘ └──────────┘ └──────────────────┘ │
│  ┌───────────┐ ┌──────────┐ ┌──────────────────┐ │
│  │ Firewall  │ │ TLS      │ │ mDNS/DNS-SD      │ │
│  │ / Policy  │ │ Engine   │ │ (discovery)       │ │
│  └───────────┘ └──────────┘ └──────────────────┘ │
├───────────────────────────────────────────────────┤
│  TCP/UDP/QUIC Stack (userspace, like smoltcp)      │
├───────────────────────────────────────────────────┤
│  NIC Driver (userspace, via Hardware Agent)        │
├───────────────────────────────────────────────────┤
│  Hardware Kernel (interrupt delivery, DMA)          │
└───────────────────────────────────────────────────┘
```

### Userspace Networking

Like Redox OS and Fuchsia, Feinix runs the TCP/IP stack in **userspace**, not in the kernel:
- **smoltcp** (Rust): Lightweight, embeddable TCP/IP stack — perfect for Feinix
- **Benefits**: Crash isolation (network stack crash doesn't crash kernel), easier to update, can run multiple stacks
- **Performance**: Slight overhead vs kernel networking, but modern userspace stacks (DPDK, io_uring) show this is negligible

### Network Agent MCP Tools

```yaml
tools:
  # Basic networking
  - name: "http_request"
    description: "Make an HTTP/HTTPS request"
    parameters:
      url: { type: "string" }
      method: { type: "string", default: "GET" }
      headers: { type: "object", optional: true }
      body: { type: "string", optional: true }

  - name: "dns_resolve"
    description: "Resolve a domain name"
    parameters:
      domain: { type: "string" }

  - name: "tcp_connect"
    description: "Open a TCP connection"
    parameters:
      host: { type: "string" }
      port: { type: "integer" }

  # Agent networking
  - name: "discover_agents"
    description: "Find agents on the local network or internet"
    parameters:
      scope: { type: "string", enum: ["local", "internet", "mesh"] }
      capability: { type: "string", optional: true }

  - name: "connect_agent"
    description: "Connect to a remote agent"
    parameters:
      agent_url: { type: "string" }
      auth: { type: "object", optional: true }

  - name: "expose_agent"
    description: "Make a local agent accessible remotely"
    parameters:
      agent_name: { type: "string" }
      scope: { type: "string", enum: ["local", "internet"] }
      auth_required: { type: "boolean", default: true }

  # Firewall
  - name: "firewall_rule"
    description: "Add/remove firewall rules"
    parameters:
      action: { type: "string", enum: ["allow", "deny", "log"] }
      direction: { type: "string", enum: ["inbound", "outbound"] }
      protocol: { type: "string" }
      port: { type: "integer", optional: true }
      domain: { type: "string", optional: true }

resources:
  - "net://interfaces"          # Network interface status
  - "net://connections"         # Active connections
  - "net://traffic"             # Traffic statistics
  - "net://agents/discovered"   # Discovered remote agents
```

---

## 2. The Network Agent

### Responsibilities
1. **TCP/IP stack management** — interface config, routing, DNS
2. **Firewall / network policy** — per-agent network access control
3. **HTTP client** — for agents that need web access
4. **Agent networking** — the Distributed Agent Protocol (see below)
5. **Discovery** — find agents on LAN and internet
6. **TLS** — certificate management, encrypted connections

### Per-Agent Network Policy

Each agent's network access is controlled by capabilities:

```yaml
# Filesystem Agent: no network access (doesn't need it)
capabilities:
  network: none

# Package Agent: access to package registries only
capabilities:
  network:
    allow:
      - "*.feinix.org"          # Official registry
      - "github.com"            # Source repos
      - "gitlab.com"
      - "crates.io"             # Rust packages
      - "pypi.org"              # Python packages
      - "registry.npmjs.org"    # JS packages
    deny: "*"                    # Everything else blocked

# Inference Agent: access to LLM API providers
capabilities:
  network:
    allow:
      - "api.openai.com"
      - "api.anthropic.com"
      - "api.together.xyz"
    deny: "*"

# User web browser: full access (with human approval for new domains)
capabilities:
  network:
    allow: "*"
    log: true
```

---

## 3. Distributed Agent Protocol (DAP)

### The Vision
Any Feinix agent should be able to call any other Feinix agent, whether it's:
- On the same machine (local IPC)
- On the local network (LAN)
- On the internet (WAN)
- On a remote cloud server

The protocol should be **transparent** — the calling agent doesn't need to know whether the target is local or remote.

### Protocol Design

DAP is MCP-over-network with authentication and encryption:

```
┌────────────────────────────────────────────────┐
│  Distributed Agent Protocol (DAP)               │
│                                                 │
│  Layer 4: MCP (tools, resources, prompts)       │
│           Standard MCP JSON-RPC messages        │
│                                                 │
│  Layer 3: Authentication & Authorization        │
│           mTLS + Agent identity tokens          │
│           Capability token exchange             │
│                                                 │
│  Layer 2: Transport                             │
│           QUIC (preferred) / TCP+TLS / WebSocket│
│                                                 │
│  Layer 1: Discovery                             │
│           mDNS (local) / DNS-SD / Registry      │
└────────────────────────────────────────────────┘
```

### Why QUIC?
- **Multiplexed**: Multiple agent streams over one connection (no head-of-line blocking)
- **Fast handshake**: 0-RTT connection establishment (critical for agent responsiveness)
- **Built-in encryption**: TLS 1.3 integrated into the protocol
- **Connection migration**: Seamless recovery from network changes
- **Mature**: Used by HTTP/3, well-implemented in Rust (quinn crate)

### DAP Message Format

Standard MCP messages with DAP envelope:

```json
{
  "dap": {
    "version": "1.0",
    "source": {
      "machine": "desktop-abc.feinix.local",
      "agent": "agent-kernel",
      "identity": "ed25519:abc123..."
    },
    "target": {
      "machine": "server-xyz.feinix.local",
      "agent": "filesystem-agent"
    },
    "auth": {
      "capability_token": "cap_x1y2z3...",
      "timestamp": "2026-03-14T12:00:00Z",
      "signature": "sig_..."
    }
  },
  "mcp": {
    "jsonrpc": "2.0",
    "id": 42,
    "method": "tools/call",
    "params": {
      "name": "filesystem.list",
      "arguments": { "path": "/shared/projects" }
    }
  }
}
```

### Transparent Local/Remote Routing

```
Agent Kernel receives: "List files on the server"

1. AK resolves "the server" → server-xyz.feinix.local
2. AK discovers server's filesystem agent via DAP discovery
3. AK calls: feinix://server-xyz.feinix.local/agents/filesystem/tools/list
4. Network Agent routes the call:
   - If local: → IPC (Tier 2/3)
   - If LAN: → DAP over QUIC (local network)
   - If WAN: → DAP over QUIC (internet, through firewall/NAT)
5. Result returned to AK, transparent to the calling agent
```

### URL Scheme

```
feinix://localhost/agents/{agent}/tools/{tool}        # Local
feinix://{machine}.local/agents/{agent}/tools/{tool}  # LAN
feinix://{domain}/agents/{agent}/tools/{tool}          # Internet
feinix://mesh/{agent-id}/tools/{tool}                  # Mesh network
```

---

## 4. Remote Agent Access

### Use Cases
1. **Remote administration**: Manage a Feinix server from your desktop
2. **Agent delegation**: Your desktop's Agent Kernel asks a powerful server to run inference
3. **Collaboration**: Multiple users' agents work together on a shared project
4. **Cloud offloading**: CPU-intensive tasks delegated to cloud Feinix instances

### Remote Desktop (Agent-Native)

Traditional remote desktop: stream pixels (VNC, RDP). Feinix can do better:

```
Option A: Pixel Streaming (compatibility)
- Standard VNC/RDP-like protocol
- Works for legacy apps
- High bandwidth

Option B: FUM Streaming (Feinix-native)
- Stream structured UI descriptions (FUM markup)
- Client renders locally (much less bandwidth)
- Agent can interact with remote UI via structured tree
- Like X11 forwarding but for MCP-native apps

Option C: Agent Forwarding
- Don't stream UI at all
- Local Agent Kernel connects to remote Agent Kernel
- Agent tool calls forwarded transparently
- Local UI shows results from remote agents
- Minimal bandwidth, maximum efficiency
```

**Recommendation**: Support all three, prefer Agent Forwarding for Feinix-native apps.

---

## 5. Agent Discovery Across Networks

### Local Network Discovery (mDNS / DNS-SD)

```
Feinix machines advertise themselves on the local network:

_feinix._tcp.local.
  → desktop-abc.feinix.local (port 9090)
  → server-xyz.feinix.local (port 9090)

_feinix-agent._tcp.local.
  → filesystem-agent._feinix-agent._tcp.desktop-abc.feinix.local
  → inference-agent._feinix-agent._tcp.server-xyz.feinix.local
```

Each advertised agent includes a TXT record with its Agent Card summary:
```
TXT: "name=filesystem-agent" "version=1.0" "trust=system" 
     "tools=read,write,list,search" "auth=required"
```

### Internet Discovery (Feinix Agent Registry)

For agents on the internet, a DNS-based registry:
```
_feinix-agent.example.com  → SRV record → agent-server.example.com:9090
                           → TXT record → agent card metadata
```

Or a centralized/federated registry (like the Feinix App Registry but for live agents):
```
https://registry.feinix.org/agents/
  → Search by capability: "find agents that can do GPU inference"
  → Returns list of available agents with connection details
```

### Semantic Discovery

The most powerful feature — find agents by **what they can do**, not by name:

```
User: "I need help rendering a 3D scene"

Agent Kernel → Network Agent:
  discover_agents(capability="3D rendering", scope="mesh")
  
Results:
  1. local/gpu-agent — your local GPU (RTX 4090, available)
  2. server-xyz/render-agent — office render server (4x A100, 70% busy)
  3. cloud/render-farm — cloud render service ($0.50/hour)
  
Agent Kernel selects optimal target based on workload, cost, latency.
```

---

## 6. Trust & Security for Remote Agents

### Mutual TLS (mTLS) Authentication

Every Feinix machine has an identity keypair (Ed25519):
```
/etc/feinix/identity/
  private.key  (never leaves the machine)
  public.key   (shared with peers)
  certificate  (signed by user or CA)
```

Remote connections require mutual authentication:
1. Client presents its certificate → Server verifies
2. Server presents its certificate → Client verifies
3. Both know who they're talking to
4. Capability tokens exchanged for authorization

### Remote Capability Model

```
Scenario: Your desktop wants to use the server's Inference Agent

1. Desktop AK sends capability request to Server AK:
   "Grant me EXECUTE on inference-agent.generate"
   
2. Server AK checks:
   - Is this desktop known and trusted? (mTLS identity)
   - Does the server's user policy allow this? 
   - What rate limits apply?
   
3. Server AK grants a scoped, time-limited capability token:
   {
     target: "inference-agent.generate",
     rights: ["execute"],
     max_tokens_per_request: 4096,
     rate_limit: "10 requests/minute",
     expires: "2026-03-14T13:00:00Z"
   }

4. Desktop AK uses this token for all subsequent inference calls
5. Token auto-expires, must be renewed
```

### Threat Mitigations for Remote Agents

| Threat | Mitigation |
|--------|-----------|
| Man-in-the-middle | mTLS with certificate pinning |
| Replay attacks | Nonces + timestamps in DAP envelope |
| Unauthorized access | Capability tokens with expiration |
| Data exfiltration | Network policies + audit logging |
| DDoS on agent endpoints | Rate limiting + connection limits |
| Rogue Feinix instances | Certificate-based identity + trust-on-first-use (TOFU) |

---

## 7. Feinix-to-Feinix Mesh

### The Mesh Concept

Multiple Feinix machines can form a **mesh network** — a peer-to-peer cluster where agents are shared:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Desktop    │◄───▶│   Laptop     │◄───▶│   Server     │
│  (RTX 4090)  │     │  (M3 Max)    │     │  (4x A100)   │
│              │     │              │     │              │
│ - Display    │     │ - Display    │     │ - Inference  │
│ - Input      │     │ - Input      │     │   (large     │
│ - Local      │     │ - Portable   │     │    models)   │
│   inference  │     │   inference  │     │ - Storage    │
│              │     │              │     │ - Render     │
└──────────────┘     └──────────────┘     └──────────────┘
         │                                       │
         │           ┌──────────────┐            │
         └──────────▶│  Raspberry   │◀───────────┘
                     │  Pi (IoT)    │
                     │ - Sensors    │
                     │ - Monitoring │
                     └──────────────┘
```

### Mesh Features
- **Agent migration**: Move a running agent from one machine to another (e.g., move inference to the server when it's available)
- **Load balancing**: Distribute agent requests across machines based on capacity
- **Fault tolerance**: If one machine goes down, its agents failover to others
- **Unified namespace**: `feinix://mesh/agents/*` sees all agents across all machines
- **Data replication**: Critical data replicated across mesh nodes

### Mesh Consensus

For mesh-wide decisions (which machine runs what, agent placement):
- **Raft consensus** for leader election (one machine is mesh coordinator)
- Lightweight — not a full Kubernetes, more like a simple cluster manager
- Mesh coordinator is elected, handles:
  - Agent placement decisions
  - Health monitoring across nodes
  - Global capability token distribution

---

## 8. Cloud & Edge Integration

### Cloud LLM Fallback

The Inference Agent can transparently fall back to cloud APIs:

```
Inference request flow:
1. Check local GPU → model loaded? capacity available?
   YES → run locally (fastest, private)
   NO  ↓
2. Check mesh peers → any peer with available GPU?
   YES → forward to peer (fast, trusted network)
   NO  ↓
3. Use cloud API → OpenAI / Anthropic / Together / etc.
   (slower, costs money, data leaves network)
   → Encrypt request, strip sensitive context
   → Use API key from user config
```

### Edge Deployment

Feinix on edge devices (Raspberry Pi, IoT, embedded):
- Minimal kernel + subset of agents
- No local inference (too weak) — relies on mesh/cloud
- Sensor agents, monitoring agents, automation agents
- Low power, always-on

### Cloud VM Deployment

Feinix as a cloud instance (AWS EC2, GCP, Azure):
- Headless mode (no Display Agent)
- Full inference capability (cloud GPUs)
- Serves as a mesh node for desktop/laptop clients
- API gateway for remote agent access

---

## Network Protocol Summary

| Protocol | Use Case | Transport | Format |
|----------|----------|-----------|--------|
| Local IPC | Same-machine agents | Shared memory / Unix socket | Binary MCP / JSON-RPC |
| DAP (LAN) | Local network agents | QUIC | MCP + DAP envelope |
| DAP (WAN) | Internet agents | QUIC + mTLS | MCP + DAP envelope |
| FUM Stream | Remote UI | QUIC | FUM markup (compressed) |
| Pixel Stream | Legacy remote desktop | TCP + TLS | VNC/RDP-compatible |
| Cloud API | LLM fallback | HTTPS | Provider-specific |

---

## Citations

1. QUIC Protocol: RFC 9000 (2021) — https://www.rfc-editor.org/rfc/rfc9000
2. mDNS: RFC 6762 — Multicast DNS
3. DNS-SD: RFC 6763 — DNS-Based Service Discovery
4. smoltcp (Rust TCP/IP): https://github.com/smoltcp-rs/smoltcp
5. quinn (Rust QUIC): https://github.com/quinn-rs/quinn
6. MCP Specification: https://spec.modelcontextprotocol.io/
7. Google A2A Protocol: https://github.com/google/A2A
8. Raft Consensus: Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (2014)
9. mTLS: https://www.cloudflare.com/learning/access-management/what-is-mutual-tls/
10. Plan 9 Network Transparency: Pike et al., "Plan 9 from Bell Labs" (1995)
