# Feinix OS — Master Architecture Document

> **Project**: Feinix — The AI-First Operating System
> **Date**: 2026-03-14
> **Status**: Research Phase — Pre-Implementation

---

## 🔥 What Is Feinix?

**Feinix** is an AI-first operating system where every system service is an MCP (Model Context Protocol) server and AI agents are first-class citizens. Unlike traditional OSes where AI is bolted on (Copilot on Windows, Siri on macOS), Feinix is **designed from the ground up** for agent-native interaction.

### The Core Idea

> In Feinix, an AI agent can do _anything_ a human can — and more — without relying on screenshots, pixel scraping, or fragile tool wrappers. The OS speaks MCP natively at every level.

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Human / Remote Agents                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              AGENT KERNEL (Master AI Agent)          │    │
│  │                                                      │    │
│  │  Router Model (1-3B, fast) ──┐                       │    │
│  │  Reasoner Model (7-70B+) ────┤── Orchestration       │    │
│  │  State Machine (fallback) ───┘                       │    │
│  │                                                      │    │
│  │  Agent Registry │ Capability Manager │ Supervision   │    │
│  └─────────────────────────────────────────────────────┘    │
│                              │                               │
│  ┌───────┬───────┬───────┬──┴──┬───────┬───────┬────────┐  │
│  │  FS   │ Net   │ Disp  │Input│ Sec   │Infer  │Package │  │
│  │ Agent │ Agent │ Agent │Agent│ Agent │Agent  │ Agent  │  │
│  │       │       │       │     │       │       │        │  │
│  │ Files │ TCP/IP│ FUM   │ KBD │ Caps  │ LLM   │ Forge  │  │
│  │ Search│ HTTP  │ Comp  │Mouse│ Audit │ Local  │ Build  │  │
│  │ CAS   │ QUIC  │ A11y  │Voice│ Policy│ Remote │ Wrap   │  │
│  └───┬───┴───┬───┴───┬───┴──┬──┴───┬───┴───┬───┴────┬───┘  │
│      │       │       │      │      │       │        │       │
│  ┌───┴───────┴───────┴──────┴──────┴───────┴────────┴───┐  │
│  │           TIERED IPC SUBSYSTEM                         │  │
│  │  Tier 3: JSON-RPC MCP  (agents, ~15-30μs)             │  │
│  │  Tier 2: Binary MCP    (services, ~1-5μs)             │  │
│  │  Tier 1: Shared Memory (data plane, ~100-500ns)       │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                               │
├──────────────────────────────┼───────────────────────────────┤
│              HARDWARE KERNEL (Rust Microkernel)              │
│                                                              │
│  Memory Manager │ Scheduler │ Interrupts │ Capabilities      │
│  (Buddy+Slab)   │(3-domain) │ (APIC)     │ (seL4-style)     │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Hardware Abstraction Layer               │    │
│  │  x86_64 │ ARM64 (future) │ RISC-V (future)          │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│              HARDWARE                                        │
│  CPU │ RAM │ GPU │ NVMe/AHCI │ NIC │ USB │ Display          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Design Decisions Summary

| Decision            | Choice                                       | Rationale                                     | Research Doc |
| ------------------- | -------------------------------------------- | --------------------------------------------- | ------------ |
| OS Model            | AI-first, MCP-native                         | No existing OS does this                      | 01, 02       |
| Hardware Kernel     | Rust microkernel                             | Safety + performance (Redox proves it)        | 04           |
| Agent Kernel        | Router + Reasoner + State Machine            | Resilience, fast routing, fallback            | 03           |
| IPC                 | 3-tier (shared mem / binary / JSON-RPC)      | Performance where needed, MCP at the top      | 02, 04       |
| Binary IPC          | Cap'n Proto                                  | Zero-copy, promise pipelining, capability RPC | 02, 04       |
| Bootloader          | Limine                                       | Modern, clean, x86_64 + ARM64                 | 04           |
| Target Arch         | x86_64 first, HAL for portability            | 90%+ market share                             | 04           |
| Agent Supervision   | Erlang-style supervision trees               | Proven at massive scale                       | 03           |
| Boot Model          | Progressive enhancement (4 phases)           | OS always works, AI enhances                  | 03           |
| UI Framework        | FUM (Feinix UI Markup)                       | Agent-optimized, declarative, accessible      | 09           |
| UI Rendering        | wgpu (Vulkan/Metal/DX12)                     | Rust-native, cross-platform GPU               | 09           |
| UI Architecture     | Structured tree first, pixels derived        | Agent access is native, not bolted on         | 09           |
| Compositor          | Custom + Smithay (Wayland compat)            | Native FUM + Linux GUI apps                   | 09           |
| Terminal            | Dual-mode (human + agent)                    | Both are first-class users                    | 09           |
| Security            | 4-layer capability + intent + approval       | Defense in depth                              | 05           |
| Agent Permissions   | Capability-based (seL4/Fuchsia-inspired)     | Unforgeable, delegable, auditable             | 05           |
| Package Manager     | AI-powered Package Agent + Forge             | Natural language install, build from source   | 06           |
| App Model           | Apps are MCP servers + optional UI           | Everything is agent-accessible                | 06           |
| Linux Compat        | Starnix-style syscall translation            | Run unmodified Linux binaries                 | 07           |
| Windows Compat      | Wine on Linux compat layer                   | Leverage 30 years of Wine development         | 07           |
| macOS Compat        | Source-level (recompile)                     | Binary compat too hard, source works          | 07           |
| Networking          | Userspace TCP/IP (smoltcp) + QUIC            | Isolation, modern transport                   | 08           |
| Distributed Agents  | DAP (MCP + auth over QUIC)                   | Transparent local/remote agent calls          | 08           |
| LLM Inference       | Local (llama.cpp) + remote (APIs) + fallback | Privacy when possible, cloud when needed      | 03           |
| Filesystem          | FeinixFS (POSIX + CAS + semantic index)      | Standard compat + AI-native features          | 02, 04       |
| User-Created Agents | Full SDK (Rust, Python, JS, Go)              | Users extend the OS with custom agents        | 06           |
| Scheduling          | 3-domain (RT, Normal, Agent)                 | Different workloads need different scheduling | 04           |

---

## 📋 Key Requirements Captured

From user conversations:

| Requirement                   | Details                                                        |
| ----------------------------- | -------------------------------------------------------------- |
| **AI-first architecture**     | MCP-native at every level, not bolted on                       |
| **Agent hierarchy**           | Master Agent Kernel + specialized sub-agents                   |
| **Human-agent collaboration** | Adaptive + collaborative, OS shifts between human/agent modes  |
| **Local + remote LLM**        | Both supported, automatic fallback                             |
| **Universal compatibility**   | Run Linux, Windows, (limited macOS), and web apps              |
| **Build from source**         | The Forge — AI-powered source building (CRITICAL feature)      |
| **Full desktop environment**  | Complete GUI with generative UI and novel design               |
| **Dual-mode everything**      | Terminal, UI, interaction — all work for both human and agent  |
| **Distributed agents**        | Feinix-to-Feinix mesh, remote agent access                     |
| **User-created agents**       | Full SDK, AI-assisted creation, community sharing              |
| **Strong security**           | Layered capabilities, human approval, prompt injection defense |
| **Runs everywhere**           | Weak PCs to supercomputers, x86_64 primary                     |
| **Name**: Feinix              | Wordplay on "phoenix" + Linux                                  |

---

## 📚 Research Documents

| #   | Document                                      | Size      | Focus                                                         |
| --- | --------------------------------------------- | --------- | ------------------------------------------------------------- |
| 01  | `01-initial-concept-research.md`              | 62KB      | MCP-native OS concept, prior art, initial architecture        |
| 02  | `02-deep-dive-mcp-ipc-agents-gui-fs.md`       | 65KB      | MCP as IPC, agent process model, GUI, filesystem, performance |
| 03  | `03-agent-kernel-architecture.md`             | 27KB      | Agent Kernel, supervision trees, cold start, generative UI    |
| 04  | `04-kernel-and-bootloader.md`                 | 29KB      | Rust microkernel, bootloader, memory, IPC tiers, drivers      |
| 05  | `05-security-and-permissions.md`              | 19KB      | Threat model, capabilities, prompt injection, audit           |
| 06  | `06-package-management-and-apps.md`           | 20KB      | Package Agent, app model, Forge, user-created agents          |
| 07  | `07-compatibility-and-syscall-translation.md` | 19KB      | Linux/Windows/macOS compat, MCP bridges                       |
| 08  | `08-networking-and-distributed-agents.md`     | 17KB      | Network agent, DAP protocol, mesh, cloud                      |
| 09  | `09-display-system-and-generative-ui.md`      | 26KB      | Display Agent, FUM, compositor, dual-mode terminal            |
| 10  | `10-master-architecture.md`                   | This file | Architecture summary, decisions, roadmap                      |

**Total research**: ~285KB of comprehensive technical documentation

---

## 🗺️ Implementation Roadmap

### Phase 0: Foundation (Bare Metal Boot)

- [ ] Set up Rust toolchain with custom x86_64 target
- [ ] Implement Limine bootloader integration
- [ ] Basic kernel: GDT, IDT, interrupt handling
- [ ] Physical memory manager (buddy allocator)
- [ ] Virtual memory (4-level page tables)
- [ ] Kernel heap (slab allocator)
- [ ] Serial output for debugging
- [ ] QEMU boot-and-test workflow
- **Milestone**: Kernel boots and prints to serial console

### Phase 1: Microkernel Core

- [ ] Process creation and management
- [ ] Basic scheduler (round-robin initially)
- [ ] Tier 1 IPC (shared memory rings)
- [ ] Tier 2 IPC (binary channels)
- [ ] Capability system (create, delegate, check)
- [ ] System call interface
- [ ] Userspace process loading (ELF)
- **Milestone**: Two userspace processes communicating via IPC

### Phase 2: Core System Agents

- [ ] Init process (starts system agents)
- [ ] Tier 3 IPC (JSON-RPC MCP gateway)
- [ ] MCP server library (libfeinix-mcp)
- [ ] Filesystem Agent (ramfs initially)
- [ ] Keyboard/mouse drivers (PS/2 for QEMU)
- [ ] Serial console agent
- [ ] Basic Security Agent (capability enforcement)
- **Milestone**: MCP tool calls working between agents

### Phase 3: Display & Interaction

- [ ] Framebuffer driver (GOP from UEFI)
- [ ] Display Agent (basic FUM renderer)
- [ ] wgpu integration (GPU-accelerated rendering)
- [ ] Input Agent (keyboard/mouse events)
- [ ] Basic FUM component library
- [ ] Dual-mode terminal (human view first)
- [ ] Feinix shell (fsh) — basic
- **Milestone**: Graphical desktop with terminal

### Phase 4: Agent Kernel

- [ ] Agent Kernel framework (supervision tree)
- [ ] Agent registration and discovery
- [ ] Static mode for all agents (no AI needed)
- [ ] Inference Agent (llama.cpp integration)
- [ ] Local LLM loading and inference
- [ ] Agent Kernel Router (small model)
- [ ] Progressive boot (Phase 0-4 boot sequence)
- **Milestone**: AI agent controlling the OS through MCP

### Phase 5: Networking & Storage

- [ ] NIC driver (virtio-net for QEMU)
- [ ] TCP/IP stack (smoltcp)
- [ ] Network Agent (HTTP, DNS, firewall)
- [ ] Block device driver (virtio-blk)
- [ ] FeinixFS v1 (basic on-disk filesystem)
- [ ] Package Agent (basic install/remove)
- **Milestone**: OS can access network, persistent storage

### Phase 6: Compatibility

- [ ] Linux syscall translation (P0: 40 core syscalls)
- [ ] ELF loader for Linux binaries
- [ ] /proc, /sys emulation
- [ ] Run bash, coreutils on Feinix
- [ ] Wayland compatibility (smithay)
- [ ] Run Linux GUI apps
- [ ] MCP bridge generator (CLI apps)
- **Milestone**: Run Firefox on Feinix

### Phase 7: Advanced Features

- [ ] Wine integration (Windows compat)
- [ ] The Forge (source building)
- [ ] Generative UI system
- [ ] Distributed Agent Protocol (DAP)
- [ ] Feinix mesh networking
- [ ] User agent SDK
- [ ] FeinixFS v2 (semantic search, embeddings)
- [ ] Cloud LLM fallback
- [ ] Agent-mode terminal
- [ ] Remote agent access
- **Milestone**: Full-featured AI-first OS

### Phase 8: Polish & Release

- [ ] Performance optimization
- [ ] Security hardening
- [ ] Real hardware drivers (NVMe, USB, real GPUs)
- [ ] Installer
- [ ] Documentation
- [ ] Community infrastructure (website, forums, registry)
- **Milestone**: Feinix 0.1 release

---

## 🔑 Critical Technical Risks

| Risk                                           | Severity | Mitigation                                                  |
| ---------------------------------------------- | -------- | ----------------------------------------------------------- |
| IPC performance (JSON-RPC overhead)            | HIGH     | 3-tier IPC, binary for hot path                             |
| Linux syscall coverage                         | HIGH     | Start with 40 core syscalls, iterate                        |
| LLM inference latency on weak hardware         | MEDIUM   | Progressive enhancement, cloud fallback                     |
| FeinixFS complexity (WinFS lessons)            | MEDIUM   | Keep on-disk simple, semantic index is separate/rebuildable |
| Agent hallucination in OS context              | HIGH     | Capability limits, validation, human approval               |
| GPU resource contention (inference vs display) | MEDIUM   | Tiered GPU memory management                                |
| Cold start (boot without AI)                   | MEDIUM   | Every agent has static mode                                 |
| Prompt injection via file/web content          | HIGH     | Data tagging, sandboxed context, behavioral monitoring      |

---

## 🔍 Key Prior Art to Study

| Project                     | Why                                                                | Priority |
| --------------------------- | ------------------------------------------------------------------ | -------- |
| **Redox OS**                | Rust microkernel, scheme-based services (~80% of our architecture) | ★★★★★    |
| **Fuchsia (Zircon + FIDL)** | Production microkernel, capability model, component framework      | ★★★★★    |
| **seL4**                    | Formally verified capability-based microkernel                     | ★★★★     |
| **Plan 9**                  | "Everything is a file server" = "Everything is an MCP server"      | ★★★★     |
| **Erlang/OTP**              | Fault-tolerant massive concurrency, supervision trees              | ★★★★     |
| **Cap'n Proto**             | Zero-copy RPC with capability-based security                       | ★★★★     |
| **MCP Spec**                | The protocol Feinix builds on                                      | ★★★★★    |
| **Wine**                    | Windows compatibility (don't reinvent, leverage)                   | ★★★      |
| **Fuchsia Starnix**         | Linux syscall compat on non-Linux kernel                           | ★★★★★    |
| **COSMIC Desktop**          | Modern Rust desktop (compositor, text, UI toolkit)                 | ★★★      |

---

## 💡 What Makes Feinix Unique

No existing OS has:

1. ✅ MCP as the native IPC protocol
2. ✅ AI agents as first-class OS citizens (not apps, not add-ons)
3. ✅ A dual-kernel model (hardware + agent)
4. ✅ Structured UI as the primary representation (not pixels)
5. ✅ Generative UI at the OS level
6. ✅ An AI-powered package manager that builds from source
7. ✅ Dual-mode everything (human + agent views simultaneously)
8. ✅ Transparent local/remote agent networking
9. ✅ AI-native filesystem with semantic search
10. ✅ Progressive enhancement boot (always works without AI)

**Feinix isn't just an OS with AI features. It's an OS designed FOR AI, that also happens to be great for humans.**
