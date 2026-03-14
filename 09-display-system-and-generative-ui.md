# Feinix OS — Display System, Generative UI & Compositor Research

> **Project**: Feinix — An AI-first operating system
> **Date**: 2026-03-14

---

## Table of Contents
1. [Display Architecture Overview](#1-display-architecture-overview)
2. [The Display Agent](#2-the-display-agent)
3. [Feinix UI Markup (FUM)](#3-feinix-ui-markup-fum)
4. [Compositor Design](#4-compositor-design)
5. [The Dual View — Human & Agent](#5-the-dual-view)
6. [Generative UI System](#6-generative-ui-system)
7. [Accessibility-First Architecture](#7-accessibility-first-architecture)
8. [Wayland Compatibility](#8-wayland-compatibility)
9. [GPU Rendering Pipeline](#9-gpu-rendering-pipeline)
10. [The Dual-Mode Terminal](#10-the-dual-mode-terminal)

---

## 1. Display Architecture Overview

### Key Principle: The UI Is a Structured Document, Not Pixels

In traditional OSes, the UI is fundamentally **pixels** — apps draw to a framebuffer, the compositor layers them. Agents can only see pixels (screenshots).

In Feinix, the UI is fundamentally a **structured tree** (like a DOM). Pixels are a rendering of that tree for human consumption. Agents read/manipulate the tree directly.

```
Traditional OS:                      Feinix:
App → Pixels → Compositor → Screen   App → FUM Tree → Compositor → Screen
                                               ↕
Agent → Screenshot → OCR → Guess     Agent → FUM Tree → Direct access

Traditional: Agent sees pixels, guesses what's on screen
Feinix: Agent reads the actual UI structure
```

---

## 2. The Display Agent

The Display Agent is an MCP server that manages all visual output:

```yaml
tools:
  # Window management
  - name: "create_window"
    parameters:
      title: { type: "string" }
      size: { type: "object", properties: { width: "int", height: "int" } }
      content: { type: "fum", description: "FUM markup for window content" }
  
  - name: "update_window"
    parameters:
      window_id: { type: "string" }
      content: { type: "fum" }
  
  - name: "close_window"
    parameters:
      window_id: { type: "string" }
  
  - name: "list_windows"
    description: "List all open windows and their content trees"
  
  # UI tree access (for agents)
  - name: "get_ui_tree"
    description: "Get the structured UI tree of a window or the entire desktop"
    parameters:
      window_id: { type: "string", optional: true }
      depth: { type: "integer", default: -1 }
  
  - name: "interact"
    description: "Interact with a UI element"
    parameters:
      element_id: { type: "string" }
      action: { type: "string", enum: ["click", "type", "scroll", "focus", "select"] }
      value: { type: "string", optional: true }
  
  # Display info
  - name: "get_displays"
    description: "List connected displays and their properties"
  
  - name: "screenshot"
    description: "Capture display as image (for legacy/debugging)"
    parameters:
      format: { type: "string", enum: ["png", "jpeg"], default: "png" }

  # Notifications
  - name: "notify"
    description: "Show a notification to the user"
    parameters:
      title: { type: "string" }
      body: { type: "string" }
      urgency: { type: "string", enum: ["low", "normal", "critical"] }
      actions: { type: "array", items: { type: "string" }, optional: true }

resources:
  - "display://screens"              # Connected displays
  - "display://windows"              # Open windows list
  - "display://ui-tree"              # Full desktop UI tree
  - "display://theme"                # Current visual theme
  - "display://focus"                # Currently focused element
```

---

## 3. Feinix UI Markup (FUM)

### Design Principles
1. **Agent-friendly**: Small token count, structured, easy for LLMs to generate
2. **Human-readable**: Designers and developers can read/write it
3. **Typed**: Schema-validated, no malformed output
4. **Declarative**: Describe WHAT, not HOW (like SwiftUI, not like Canvas)
5. **Reactive**: State changes propagate automatically (like React)
6. **Accessible by default**: Every element has semantic meaning

### FUM Syntax

```yaml
# FUM uses a YAML-like declarative syntax
# Every element has: type, properties, children, and an implicit accessibility node

window:
  title: "File Browser"
  size: [800, 600]
  theme: "system"
  
  layout: column
  children:
    # Header bar
    - bar:
        style: "titlebar"
        children:
          - icon: "folder"
          - text: "Documents"
            style: "title"
          - spacer: {}
          - button:
              label: "New Folder"
              icon: "folder-plus"
              action: { tool: "filesystem.mkdir", args: { path: "$cwd/New Folder" } }
          - button:
              label: "Upload"
              icon: "upload"
              action: { event: "show-upload-dialog" }
    
    # Search bar
    - input:
        id: "search"
        placeholder: "Search files..."
        on_change: { tool: "filesystem.search", args: { query: "$value", path: "$cwd" } }
    
    # File list
    - list:
        id: "file-list"
        data: "$files"
        template:
          row:
            on_click: { event: "select-file", data: "$item" }
            on_double_click: { tool: "filesystem.open", args: { path: "$item.path" } }
            children:
              - icon: "$item.icon"
              - column:
                  children:
                    - text: "$item.name"
                      style: "body"
                    - text: "$item.modified | relative_time"
                      style: "caption"
              - text: "$item.size | human_size"
                style: "caption"
    
    # Status bar
    - bar:
        style: "status"
        children:
          - text: "$files.length files"
          - spacer: {}
          - text: "$selection.length selected"

# State management
state:
  cwd: "/home/user/documents"
  files: { source: "filesystem.list", args: { path: "$cwd" }, refresh: "on_change" }
  selection: []
```

### FUM vs Alternatives

| Feature | FUM | HTML/CSS | SwiftUI | QML | Flutter |
|---------|-----|----------|---------|-----|---------|
| Token efficiency | ★★★★★ | ★★ | ★★★ | ★★★ | ★★★ |
| Agent generation | ★★★★★ | ★★★ | ★★★ | ★★★ | ★★ |
| Learning curve | ★★★★ | ★★★ | ★★★ | ★★★ | ★★★ |
| Type safety | ★★★★ | ★ | ★★★★★ | ★★★ | ★★★★ |
| Accessibility | ★★★★★ | ★★★ | ★★★★ | ★★★ | ★★★ |
| Native perf | ★★★★★ | ★★ | ★★★★★ | ★★★★ | ★★★★ |
| Ecosystem | ★ (new) | ★★★★★ | ★★★★ | ★★★ | ★★★★ |

FUM trades ecosystem maturity for agent-optimization and native performance.

### FUM Component Library

Built-in components:
```
Layout:    column, row, stack, grid, scroll, spacer
Text:      text, heading, code, markdown
Input:     input, textarea, select, checkbox, radio, slider, toggle, date-picker
Action:    button, icon-button, link, menu, context-menu
Display:   image, video, canvas, chart, map, progress, badge, avatar
Container: card, dialog, sheet, drawer, tab-view, split-view, accordion
Feedback:  toast, alert, tooltip, popover
Data:      list, table, tree-view, timeline
```

### Custom Components

Users/developers can define reusable FUM components:
```yaml
component:
  name: "file-card"
  parameters:
    file: { type: "FileInfo" }
    on_open: { type: "action" }
  
  template:
    card:
      on_click: "$on_open"
      children:
        - image: "$file.thumbnail"
          size: [120, 80]
          fallback: { icon: "$file.icon", size: 48 }
        - text: "$file.name"
          style: "body"
          max_lines: 2
        - text: "$file.size | human_size"
          style: "caption"
```

---

## 4. Compositor Design

### Architecture

```
┌────────────────────────────────────────────────┐
│                  Display Agent                  │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │            FUM Compositor                  │ │
│  │                                            │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────────┐ │ │
│  │  │ Layout  │ │ Style   │ │ Animation   │ │ │
│  │  │ Engine  │ │ Engine  │ │ Engine      │ │ │
│  │  └────┬────┘ └────┬────┘ └──────┬──────┘ │ │
│  │       └───────────┼─────────────┘         │ │
│  │                   ▼                        │ │
│  │  ┌──────────────────────────────────────┐ │ │
│  │  │         Render Tree                   │ │ │
│  │  │  (positioned, styled elements)        │ │ │
│  │  └───────────────┬──────────────────────┘ │ │
│  │                  ▼                         │ │
│  │  ┌──────────────────────────────────────┐ │ │
│  │  │      GPU Renderer (wgpu/Vulkan)       │ │ │
│  │  │  → Framebuffer → Display              │ │ │
│  │  └──────────────────────────────────────┘ │ │
│  │                                            │ │
│  │  ┌──────────────────────────────────────┐ │ │
│  │  │     Wayland Compatibility Layer       │ │ │
│  │  │  (for Linux GUI apps)                 │ │ │
│  │  └──────────────────────────────────────┘ │ │
│  └───────────────────────────────────────────┘ │
│                                                 │
│  ┌───────────────────────────────────────────┐ │
│  │         Accessibility / Agent Tree         │ │
│  │  (parallel structured representation)      │ │
│  └───────────────────────────────────────────┘ │
└────────────────────────────────────────────────┘
```

### Rendering Pipeline

```
1. FUM Markup (from apps/agents)
       │
2. FUM Parser → UI Tree (structured, typed)
       │
3. Layout Engine → Position + Size calculation
   (Flexbox-like algorithm, similar to Yoga/Taffy)
       │
4. Style Engine → Colors, fonts, borders, shadows
   (Design tokens from theme, cascading)
       │
5. Animation Engine → Interpolated values for transitions
       │
6. Render Tree → Optimized draw commands
       │
7. GPU Renderer (wgpu) → Draw calls → Framebuffer
       │
8. Display → Pixels on screen
```

### Rendering Engine: wgpu

- **wgpu**: Rust-native GPU abstraction over Vulkan, Metal, DX12, OpenGL
- Cross-platform by design — works on any GPU Feinix supports
- Used by: Firefox (WebGPU), Bevy game engine, many Rust GUI projects
- Perfect for Feinix: Rust-native, high-performance, portable

### Layout Engine: Taffy

- **Taffy**: Rust implementation of Flexbox and CSS Grid layout algorithms
- Used by: Dioxus, Bevy UI, other Rust GUI frameworks
- Fast, correct, well-tested
- Feinix extends Taffy with FUM-specific layout primitives

---

## 5. The Dual View — Human & Agent

### Core Innovation

Every UI element exists in TWO representations simultaneously:

```
┌─────────────────────┐     ┌──────────────────────┐
│   Human View         │     │   Agent View          │
│   (Visual)           │     │   (Structured)        │
│                      │     │                       │
│  ┌──────────────┐   │     │  {                    │
│  │ 📁 Documents │   │     │    type: "list",      │
│  │ ┌──────────┐ │   │     │    items: [           │
│  │ │📄 Report │ │   │     │      {                │
│  │ │  2.3 MB  │ │   │     │        name: "Report",│
│  │ └──────────┘ │   │     │        size: 2300000, │
│  │ ┌──────────┐ │   │     │        type: "pdf",   │
│  │ │📄 Notes  │ │   │     │        actions: [     │
│  │ │  45 KB   │ │   │     │          "open",      │
│  │ └──────────┘ │   │     │          "rename",    │
│  │              │   │     │          "delete"     │
│  │ [New Folder] │   │     │        ]              │
│  └──────────────┘   │     │      },               │
│                      │     │      ...              │
│  Human: sees pixels, │     │    ]                  │
│  clicks with mouse   │     │  }                    │
│                      │     │                       │
│                      │     │  Agent: reads JSON,   │
│                      │     │  calls tools directly │
└─────────────────────┘     └──────────────────────┘
```

### Implementation

The FUM tree is the **single source of truth**. Both views derive from it:
- **Human view**: FUM Tree → Layout → Style → GPU Render → Pixels
- **Agent view**: FUM Tree → Serialize to JSON → MCP resource

When an agent calls `display.interact(element_id, "click")`:
1. The FUM tree processes the action (same as if human clicked)
2. Both views update simultaneously
3. Human sees the visual result, agent sees the structured result

### Adaptive Mode Switching

```
┌────────────────────────────────────────────────┐
│  Mode Detection                                 │
│                                                 │
│  Human-Primary:                                 │
│  - Mouse/keyboard activity detected             │
│  - Full visual rendering at display refresh rate│
│  - Animations enabled                           │
│  - Agent view: maintained but lower priority    │
│                                                 │
│  Agent-Primary:                                 │
│  - No human input for N seconds                 │
│  - Reduce visual rendering (lower FPS or pause) │
│  - Agent view: full speed, high priority        │
│  - Visual: show agent activity indicator        │
│                                                 │
│  Collaborative:                                 │
│  - Both active simultaneously                   │
│  - Full visual rendering                        │
│  - Agent activity highlighted in UI             │
│  - Agent actions shown with visual indicators   │
│    ("Agent is editing paragraph 3...")           │
└────────────────────────────────────────────────┘
```

---

## 6. Generative UI System

### How It Works

Agents can generate entire UIs on-the-fly based on context:

```
User: "Show me a dashboard of my system health"

Agent Kernel → Inference Agent:
  "Generate a FUM dashboard showing: CPU, RAM, GPU, disk, network, 
   running agents, recent activity"

Inference Agent generates FUM:
  window:
    title: "System Health"
    layout: grid
    columns: 3
    children:
      - card:
          title: "CPU"
          children:
            - chart:
                type: "line"
                data: { source: "hw.cpu_history", refresh: "1s" }
            - text: "$hw.cpu_usage%"
              style: "headline"
      - card:
          title: "Memory"
          children:
            - progress:
                value: "$hw.memory_used"
                max: "$hw.memory_total"
            - text: "$hw.memory_used | human_size / $hw.memory_total | human_size"
      - card:
          title: "Active Agents"
          children:
            - list:
                data: { source: "agent-kernel.list_agents" }
                template:
                  row:
                    - badge: "$item.status"
                      color: { running: "green", degraded: "yellow", stopped: "red" }
                    - text: "$item.name"
      # ... more cards

Display Agent renders this immediately.
User sees a custom dashboard that was generated in ~1-2 seconds.
```

### Streaming Generative UI

Like Vercel AI SDK, FUM can be **streamed** — the UI appears progressively:

```
1. Agent starts generating FUM
2. First card rendered immediately (user sees partial UI)
3. More cards stream in as they're generated
4. UI is interactive even while more content is being generated
5. Final UI complete in 1-3 seconds
```

### Generative UI Templates

For common patterns, pre-built templates that agents fill in:

```yaml
# Template: settings-page
template: "settings-page"
data:
  title: "Network Settings"
  sections:
    - name: "Wi-Fi"
      settings:
        - { key: "wifi_enabled", type: "toggle", label: "Enable Wi-Fi" }
        - { key: "wifi_network", type: "select", label: "Network", options: "$net.wifi_networks" }
    - name: "Firewall"
      settings:
        - { key: "firewall_enabled", type: "toggle", label: "Enable Firewall" }
        - { key: "firewall_rules", type: "list", label: "Rules" }
```

Templates are faster than full generation and more consistent.

---

## 7. Accessibility-First Architecture

### The Key Insight

In traditional OSes, accessibility is an afterthought — apps build a visual UI, then add an accessibility tree on top (often poorly). Agents then use this accessibility tree as a workaround to interact with the UI.

In Feinix, **the accessibility tree IS the primary UI representation**. Visual rendering is derived from it, not the other way around.

```
Traditional: Visual UI → (optional) Accessibility Tree → (hacky) Agent Access
Feinix:      FUM Tree → Agent Access (native) + Visual Rendering (derived)
```

### Benefits
1. **100% agent coverage**: Every UI element is always accessible to agents (it's the source of truth)
2. **100% accessibility compliance**: Screen readers, switch access, voice control all work perfectly (it's the same tree)
3. **Consistent**: No mismatch between what human sees and what agent sees
4. **Testing**: UI can be tested programmatically without visual rendering

### Accessibility Features (Built-in)

| Feature | Implementation |
|---------|---------------|
| Screen reader | Reads FUM tree directly (no need for separate a11y layer) |
| Voice control | Input Agent processes voice → Agent Kernel routes to UI actions |
| High contrast / themes | Style Engine applies alternative theme to same FUM tree |
| Font scaling | Layout Engine recalculates with scaled font sizes |
| Keyboard navigation | FUM tree defines tab order and keyboard shortcuts |
| Switch/eye tracking | Input Agent maps alternative input to standard UI interactions |
| Semantic labels | Every FUM element has a `label` property (required by schema) |
| Live regions | FUM elements can be marked as `live: "polite"|"assertive"` for screen reader updates |

---

## 8. Wayland Compatibility

### Why Wayland?

Linux GUI apps use Wayland (or X11). For Feinix's Linux compatibility layer to show GUI apps, it needs a Wayland compositor.

### Architecture

```
┌──────────────────────────────────────────┐
│  Linux GUI App (runs in Linux compat)     │
│  → Thinks it's connecting to Wayland      │
├──────────────────────────────────────────┤
│  Feinix Wayland Shim                      │
│  → Implements wl_compositor, wl_surface,  │
│    xdg_shell, etc.                        │
│  → Translates Wayland buffers → FUM       │
│    window with embedded texture           │
├──────────────────────────────────────────┤
│  Display Agent                            │
│  → Composites FUM windows + Wayland       │
│    windows together                       │
│  → Wayland windows get an auto-generated  │
│    agent tree (via accessibility bridge)   │
└──────────────────────────────────────────┘
```

### Agent Access to Wayland Apps

For legacy Linux GUI apps running through Wayland:
1. **Best case**: App supports AT-SPI2 (Linux accessibility) → map to FUM agent tree
2. **Good case**: App has a CLI/API alongside GUI → MCP bridge to CLI/API
3. **Fallback**: Screenshot + OCR (like Anthropic computer use) — worst case but always works

### Wayland Protocol Implementation

Use **smithay** (Rust Wayland compositor library):
- **Repo**: https://github.com/Smithay/smithay
- Pure Rust, actively maintained
- Handles Wayland protocol details
- Used by: cosmic-comp (System76's COSMIC compositor), niri, and others

---

## 9. GPU Rendering Pipeline

### wgpu Rendering

```
FUM Render Tree
      │
      ▼
┌─────────────────┐
│  wgpu Renderer   │
│                  │
│  1. Text Atlas   │  → GPU texture with pre-rendered glyphs
│  2. Shape Pass   │  → Rectangles, borders, shadows (instanced)
│  3. Image Pass   │  → Textures, icons, thumbnails
│  4. Wayland Pass │  → Composited Wayland surface textures
│  5. Overlay Pass │  → Notifications, tooltips, popups
│  6. Cursor Pass  │  → Hardware cursor or software cursor
│                  │
│  Output: Framebuffer → Display
└─────────────────┘
```

### Text Rendering

Options for GPU text rendering in Rust:
- **cosmic-text**: Text shaping/layout (used by COSMIC desktop)
- **swash**: Font introspection and shaping
- **fontdue**: Simple, fast font rasterization
- **glyphon**: GPU text rendering for wgpu

### Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Frame rate | 60 FPS (144 FPS on capable displays) | Consistent, no drops |
| Input latency | < 16ms (one frame) | From keypress to visual |
| UI generation | < 2s for generative UI | Streaming start < 200ms |
| Window open | < 100ms | From request to first frame |
| Compositor overhead | < 5% CPU | Low power consumption |

---

## 10. The Dual-Mode Terminal

### Architecture

```
┌────────────────────────────────────────────────────┐
│              Terminal MCP Server                     │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │  Session Manager                             │   │
│  │  (multiple sessions, tabs, splits)           │   │
│  └──────────────┬──────────────────────────────┘   │
│                 │                                    │
│  ┌──────────────▼──────────────────────────────┐   │
│  │  PTY Process                                 │   │
│  │  (shell: fsh, bash, zsh, python, etc.)       │   │
│  └──────────┬─────────────────────┬────────────┘   │
│             │                     │                  │
│  ┌──────────▼──────────┐ ┌───────▼──────────────┐  │
│  │  Human View          │ │  Agent View           │  │
│  │                      │ │                       │  │
│  │  VT100/xterm-256    │ │  Structured output:   │  │
│  │  ANSI escape codes  │ │  {                    │  │
│  │  Syntax highlighting│ │    "command": "ls",   │  │
│  │  Inline images      │ │    "exit_code": 0,   │  │
│  │  (Kitty/Sixel)      │ │    "stdout": [...],  │  │
│  │  Mouse support      │ │    "files": [...]    │  │
│  │                      │ │  }                    │  │
│  │  User types, reads,  │ │                       │  │
│  │  scrolls             │ │  Agent calls tools,   │  │
│  │                      │ │  reads structured data│  │
│  └──────────────────────┘ └───────────────────────┘  │
└────────────────────────────────────────────────────┘
```

### Terminal MCP Tools

```yaml
tools:
  - name: "execute"
    description: "Execute a command in the terminal"
    parameters:
      command: { type: "string" }
      working_dir: { type: "string", optional: true }
      env: { type: "object", optional: true }
      timeout: { type: "integer", optional: true }
    returns:
      stdout: { type: "string" }
      stderr: { type: "string" }
      exit_code: { type: "integer" }

  - name: "execute_interactive"
    description: "Start an interactive process"
    parameters:
      command: { type: "string" }
    returns:
      session_id: { type: "string" }

  - name: "send_input"
    description: "Send input to an interactive process"
    parameters:
      session_id: { type: "string" }
      input: { type: "string" }

  - name: "read_output"
    description: "Read output from an interactive process"
    parameters:
      session_id: { type: "string" }

  - name: "list_sessions"
    description: "List active terminal sessions"

  - name: "get_history"
    description: "Get command history"
    parameters:
      count: { type: "integer", default: 50 }
```

### Feinix Shell (fsh)

The default shell, designed for both human and agent use:

```
Human mode:
  $ ls -la
  total 48
  drwxr-xr-x  5 user user 4096 Mar 14 12:00 .
  -rw-r--r--  1 user user 2300 Mar 14 11:30 report.pdf
  ...

Agent mode (same command, structured output):
  {
    "command": "ls",
    "flags": ["-l", "-a"],
    "results": [
      { "name": ".", "type": "dir", "permissions": "rwxr-xr-x", "size": 4096 },
      { "name": "report.pdf", "type": "file", "permissions": "rw-r--r--", "size": 2300 }
    ]
  }

AI-enhanced features for humans:
  $ "find all PDFs modified this week"  
  → fsh interprets NL via Agent Kernel
  → translates to: find . -name "*.pdf" -mtime -7
  → shows both the command and results
  
  $ fix last error
  → fsh reads last command's stderr
  → Agent suggests fix
  → User approves or edits
```

### Rich Terminal Features

| Feature | Protocol | Human | Agent |
|---------|----------|-------|-------|
| Inline images | Kitty graphics / Sixel | Displayed | Base64 data + metadata |
| Hyperlinks | OSC 8 | Clickable | URL strings |
| File previews | Custom protocol | Thumbnails | File metadata |
| Progress bars | ANSI | Visual bar | { percent: 67 } |
| Tables | Unicode box drawing | Pretty tables | JSON arrays |
| Syntax highlighting | ANSI colors | Colored code | AST + tokens |
| Notifications | OSC 9 / OSC 777 | Toast popup | Structured event |

---

## Summary: Display System Principles

1. **Structure first, pixels second** — FUM tree is the truth, rendering is derived
2. **Every element is agent-accessible** — no separate accessibility layer needed
3. **Generative UI is native** — agents create custom interfaces on the fly
4. **Dual view always active** — human and agent views are maintained simultaneously
5. **Wayland compatibility** — Linux GUI apps just work (via smithay)
6. **GPU-accelerated** — wgpu renders at 60+ FPS on any modern GPU
7. **Streaming** — UI appears progressively, interactive before fully loaded
8. **Adaptive** — shifts between human-primary and agent-primary modes

---

## Citations

1. wgpu: https://wgpu.rs/ — Rust GPU abstraction layer
2. Taffy (layout): https://github.com/DioxusLabs/taffy
3. Smithay (Wayland): https://github.com/Smithay/smithay
4. cosmic-text: https://github.com/pop-os/cosmic-text
5. Vercel AI SDK Generative UI: https://sdk.vercel.ai/docs/ai-sdk-rsc
6. W3C ARIA (Accessibility): https://www.w3.org/WAI/ARIA/
7. AT-SPI2: https://gitlab.gnome.org/GNOME/at-spi2-core
8. Kitty Graphics Protocol: https://sw.kovidgoyal.net/kitty/graphics-protocol/
9. SwiftUI: https://developer.apple.com/xcode/swiftui/
10. COSMIC Desktop (System76): https://github.com/pop-os/cosmic-epoch
