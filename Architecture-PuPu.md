# Architecture - PuPu

[Home](https://github.com/haoxiang-xu/PuPu/wiki/Home) | [Architecture](https://github.com/haoxiang-xu/PuPu/wiki/Architecture) | [Architecture - Mini UI](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Mini-UI) | [Architecture - Miso](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Miso)

This page covers the product layer that turns Mini UI plus Electron plus Miso into the PuPu application.

## App Shell

The root renderer path is:

- `src/index.js` mounts `App`
- `src/App.js` wires the router
- `src/CONTAINERs/config/container.js` provides the app shell

Key shell responsibilities:

- theme initialization and persistence
- TitleBar mounting
- SideMenu mounting
- init setup modal gating
- environment helpers such as system theme and runtime platform

Important routes:

- `/` -> main chat experience
- `/mini` -> Mini UI demo and showroom

## Renderer Boundary

Feature code should go through one of these layers:

- `src/SERVICEs/api.js` for business/domain flows
- `src/SERVICEs/bridges/*.js` for near-native renderer helpers such as runtime and theme

Avoid direct use of:

- `window.misoAPI`
- `window.ollamaAPI`
- `window.themeAPI`
- `window.windowStateAPI`
- raw `fetch(...)` to Miso from page or component code

Why this matters:

- `api.miso.js` injects stored settings, workspace roots, provider keys, and memory options
- bridge helpers normalize errors and timeouts
- pages stay decoupled from preload implementation details

## Local State And Persistence

Main local persistence layers:

- `localStorage["settings"]`
  - appearance
  - runtime workspace root and named workspaces
  - model provider settings
  - memory settings
- chat session storage via `src/SERVICEs/chat_storage.js`
  - messages
  - selected model
  - selected toolkits
  - selected workspace IDs
  - system prompt overrides
  - trace frame subsets
- IndexedDB via `src/SERVICEs/attachment_storage.js`
  - attachment payload durability in the `pupu_attachment_payloads` database

Important storage contracts:

- default workspace root: `settings.runtime.workspace_root`
- named workspaces: `settings.runtime.workspaces`
- per-chat selection: `chat.selectedWorkspaceIds`

Do not replace those contracts casually. The renderer and sidecar both depend on them.

## Chat Flow

The main chat screen lives in `src/PAGEs/chat/chat.js`.

Normal chat behavior:

1. bootstrap stored chats
2. load messages, drafts, selected model, toolkits, and workspace IDs
3. read memory settings and system prompt overrides
4. call `api.miso.startStreamV2(...)`
5. receive frames and tokens through the preload stream client
6. update the in-memory message list
7. persist the trimmed chat state back through `chat_storage`

`api.miso.js` is the critical renderer adapter. It injects:

- provider API keys when needed
- default workspace root and resolved workspace paths
- `workspaceRoot`, `workspace_root`, and `workspace_roots`
- memory settings
- `system_prompt_v2`

## Tool Confirmation And Trace Frames

PuPu does not only display final assistant text. It also tracks runtime traces and tool confirmation state.

Important behaviors:

- tool confirmation requests flow through `respondToolConfirmation(...)`
- assistant messages may accumulate `traceFrames`
- trace frames are persisted in trimmed form by `chat_storage.js`
- request frames, memory frames, tool frames, and error frames help debug runtime behavior without going straight to Python logs

When changing trace behavior, inspect both:

- the renderer frame handling in `src/PAGEs/chat/chat.js`
- the sidecar frame emission rules in `miso_runtime/server/routes.py`

## Runtime Utilities

PuPu uses Electron-backed runtime services for app-only capabilities such as:

- workspace path validation and folder picking
- runtime folder opening
- runtime storage inspection and cleanup
- memory size inspection
- Chrome devtools toggling in development
- app update status on packaged macOS and Windows builds

The ownership path is:

- renderer bridge helper
- preload bridge
- IPC channel
- Electron main service

If a feature needs native runtime access, add it through that stack instead of bypassing it from the page layer.

## Native Services In Electron Main

The Electron main process starts several services on app ready:

- main window service
- runtime service
- Ollama service
- Miso service
- update service

That means PuPu is not just a React app with Electron packaging. It is a multi-process desktop runtime with a deliberate boundary between UI state, native access, and model execution.
