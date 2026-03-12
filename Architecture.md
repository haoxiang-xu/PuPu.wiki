# Architecture

[Home](https://github.com/haoxiang-xu/PuPu/wiki/Home) | [To Developer](https://github.com/haoxiang-xu/PuPu/wiki/To-Developer) | [Setup](https://github.com/haoxiang-xu/PuPu/wiki/Setup) | [Deployment](https://github.com/haoxiang-xu/PuPu/wiki/Deployment) | [Architecture - Mini UI](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Mini-UI) | [Architecture - Miso](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Miso) | [Architecture - PuPu](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-PuPu)

This page is the top-level map. It is intentionally shallow. Read the sub-pages before changing one layer in isolation.

## The Boundary Model

```mermaid
flowchart LR
  UI["Renderer UI<br/>src/PAGEs + src/COMPONENTs"] --> API["Renderer APIs<br/>src/SERVICEs/api.js + bridge helpers"]
  API --> Preload["Preload bridge<br/>electron/preload/*"]
  Preload --> IPC["IPC channels<br/>electron/shared/channels.js"]
  IPC --> Main["Electron main services<br/>electron/main/*"]
  Main --> Miso["Miso sidecar<br/>miso_runtime/server/*"]
  Main --> Native["Native runtime services<br/>window, theme, update, filesystem, Ollama"]
```

## Main Responsibilities

- Renderer UI
  - Owns pages, settings screens, chat presentation, and local interaction state.
- Renderer APIs
  - Normalize payloads, inject stored settings, wrap bridge calls, and isolate the UI from raw preload globals.
- Preload bridge
  - Exposes safe APIs such as `misoAPI`, `themeAPI`, `ollamaAPI`, and `windowStateAPI`.
- Electron main
  - Owns IPC handlers, BrowserWindow lifecycle, Miso startup, Ollama startup, updates, and OS-level runtime access.
- Miso sidecar
  - Owns model catalogs, toolkit catalogs, chat streaming, tool confirmation, memory, and workspace-aware tool attachment.

## Canonical Chat Request Path

The normal v2 chat path starts in the chat page and ends in the Miso sidecar:

```mermaid
sequenceDiagram
  participant Chat as Chat page
  participant API as api.miso
  participant Preload as preload stream client
  participant Main as Electron main
  participant Miso as Miso /chat/stream/v2

  Chat->>API: startStreamV2(payload, handlers)
  API->>API: inject system prompt, memory, provider keys, workspace roots
  API->>Preload: normalized payload
  Preload->>Main: CHANNELS.MISO.STREAM_START_V2
  Main->>Miso: POST /chat/stream/v2
  Miso-->>Main: SSE frames
  Main-->>Preload: stream event envelopes
  Preload-->>Chat: onFrame / onToken / onDone / onError
```

## Contracts To Respect

- `api.miso.startStreamV2(payload, handlers)` is the renderer entrypoint for chat streaming.
- `window.*API` namespaces are preload implementation details. Product code should prefer `src/SERVICEs/api.js` or renderer bridge helpers.
- Workspace storage is split across:
  - `settings.runtime.workspace_root`
  - `settings.runtime.workspaces`
  - `chat.selectedWorkspaceIds`
- Runtime data is stored under the Electron `userData` directory, including:
  - `memory/qdrant`
  - `memory/sessions`
  - long-term memory profile data
- Packaging commands come from `package.json` scripts. Do not invent alternate command names in docs or release runbooks.

## Read Next

- [Architecture - Mini UI](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Mini-UI)
- [Architecture - Miso](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Miso)
- [Architecture - PuPu](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-PuPu)
