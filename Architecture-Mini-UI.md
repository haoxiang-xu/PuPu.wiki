# Architecture - Mini UI

[Home](https://github.com/haoxiang-xu/PuPu/wiki/Home) | [Architecture](https://github.com/haoxiang-xu/PuPu/wiki/Architecture) | [Architecture - Miso](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Miso) | [Architecture - PuPu](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-PuPu)

Mini UI is the in-repo UI foundation for PuPu. It is not a separately versioned npm package. It exists to provide shared primitives, local theme tokens, and a few runtime adapters that make the renderer behave consistently in Electron and in the browser demo route.

## What Lives In Mini UI

Primary directories:

- `src/BUILTIN_COMPONENTs/`
  - visual primitives such as buttons, inputs, modals, markdown, icons, tooltips, spinners, explorer, and flow editor
- `src/BUILTIN_COMPONENTs/mini_react/`
  - small runtime helpers such as `mini_router`, `mini_use`, and `mini_storage`
- `src/BUILTIN_COMPONENTs/theme/`
  - the default Mini UI theme manifest and token JSON
- `src/PAGEs/demo/`
  - the `/mini` demo page and showrooms used to browse built-in components

## What Mini UI Is Responsible For

- Shared look and feel across product surfaces
- Theme tokens and component-level styling defaults
- Runtime-aware routing behavior
  - `mini_router` chooses `HashRouter` inside Electron and `BrowserRouter` elsewhere
- Basic environment hooks
  - `mini_use` exposes helpers such as system theme, window size, runtime platform, mouse state
- Demo coverage through `/mini`

## What Does Not Belong In Mini UI

Do not put these into `BUILTIN_COMPONENTs`:

- Chat-specific rendering behavior
- Workspace selection logic
- Provider settings logic
- Miso request shaping
- Feature-level state machines for PuPu screens

That behavior belongs in:

- `src/COMPONENTs/` for reusable product components
- `src/PAGEs/` for page flows
- `src/SERVICEs/` for APIs, storage, and bridge wrappers

## Placement Rules

Add something to `BUILTIN_COMPONENTs` when all of these are true:

- It is generic enough to be reused in multiple product areas
- It does not depend on chat, provider, workspace, or sidecar domain knowledge
- It can be demoed meaningfully on `/mini`

Keep it in product code when any of these are true:

- The component exists only for PuPu business logic
- The component depends on product storage contracts or request payloads
- The component would be confusing or fake in the generic demo route

## Theme Model

The default theme lives in `src/BUILTIN_COMPONENTs/theme/default_mini_theme.json`.

That theme defines tokens for shared UI concerns such as:

- colors
- typography
- markdown rendering
- modal appearance
- button appearance
- input, select, slider, and switch styling

PuPu's `ConfigContainer` loads theme data from the Mini UI theme manifest and propagates it through the renderer.

## The `/mini` Route

`/mini` is the Mini UI browser and showroom. It is useful for:

- visual regression checks
- validating component states before wiring product logic
- quickly comparing theme changes
- checking whether a refactor broke generic primitives

Treat it as a baseline preview surface, not as product documentation or marketing.

## Design Guidance For Contributors

- Keep Mini UI generic
- Prefer stable props over product-specific shortcuts
- If a change affects a shared primitive, verify the `/mini` page as part of your local smoke test
- If a component needs product storage, provider logic, or sidecar knowledge, move it back out of Mini UI
