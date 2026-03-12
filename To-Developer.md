# To Developer

[Home](https://github.com/haoxiang-xu/PuPu/wiki/Home) | [Setup](https://github.com/haoxiang-xu/PuPu/wiki/Setup) | [Deployment](https://github.com/haoxiang-xu/PuPu/wiki/Deployment) | [Architecture](https://github.com/haoxiang-xu/PuPu/wiki/Architecture) | [Code of Conduct](https://github.com/haoxiang-xu/PuPu/wiki/Code-of-Conduct)

This wiki is for contributors working on the PuPu codebase. It does not repeat end-user installation instructions from the public README. The goal here is to help you understand the development environment, the process boundaries, and the conventions that keep the app maintainable.

## What PuPu Is

PuPu is a desktop AI client built from three cooperating layers:

- `Mini UI`: the in-repo UI foundation and light runtime adapters under `src/BUILTIN_COMPONENTs`.
- `PuPu`: the product layer, including the React renderer, chat flows, settings, storage, and the Electron shell.
- `Miso`: a local Python sidecar process that provides chat streaming, toolkits, model catalog data, and memory services.

Think about the repo in that order. UI primitives live in `Mini UI`, product behavior lives in `PuPu`, and model/tool/memory execution lives in `Miso`.

## Recommended Reading Order

1. [Setup](https://github.com/haoxiang-xu/PuPu/wiki/Setup) to get the local environment working.
2. [Architecture](https://github.com/haoxiang-xu/PuPu/wiki/Architecture) to understand the renderer, preload, main-process, and sidecar boundary.
3. [Architecture - Mini UI](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Mini-UI) before changing shared UI primitives.
4. [Architecture - PuPu](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-PuPu) before changing pages, settings, storage, or renderer APIs.
5. [Architecture - Miso](https://github.com/haoxiang-xu/PuPu/wiki/Architecture-Miso) before changing streaming, memory, toolkits, or sidecar startup behavior.
6. [Deployment](https://github.com/haoxiang-xu/PuPu/wiki/Deployment) before building release artifacts.
7. [Code of Conduct](https://github.com/haoxiang-xu/PuPu/wiki/Code-of-Conduct) before opening a PR.

## Repo Map

```text
PuPu/
|- src/
|  |- BUILTIN_COMPONENTs/  Mini UI primitives, theme, mini router, shared hooks
|  |- COMPONENTs/          Product-level UI modules such as settings, workspace, toolkit
|  |- PAGEs/               Top-level screens such as chat and the /mini demo page
|  |- SERVICEs/            Renderer APIs, storage, bridge wrappers, request shaping
|  |- CONTAINERs/          App shell containers and context wiring
|  `- electron/tests/      Mirror tests for Electron contracts from the renderer side
|- electron/
|  |- main/                BrowserWindow lifecycle, runtime services, IPC handlers
|  |- preload/             Exposed bridge namespaces and stream clients
|  `- shared/              Shared channel definitions
|- miso_runtime/
|  |- server/              Flask app, routes, memory factory, sidecar entrypoint
|  |- scripts/             Sidecar build scripts
|  `- dist/                Built miso-server artifacts
|- public/                 Electron preload shim, HTML shell, icons, static assets
|- scripts/                Repo-level helper scripts such as Python venv bootstrap
|- README.md               Public project README
`- package.json            App scripts, Electron builder config, runtime dependencies
```

## Working Rules

- Treat `src/SERVICEs/api.js` and the bridge helpers as the renderer boundary. Feature code should not call `window.*API` directly.
- Treat `miso_runtime/server/routes.py` and `miso_runtime/server/miso_adapter.py` as sidecar contracts. Do not change payloads casually.
- Treat `BUILTIN_COMPONENTs` as shared infrastructure. Product-specific behavior belongs in `COMPONENTs` or `PAGEs`.
- Prefer commands, paths, and source-of-truth config over release numbers when writing docs. The repo has older `README` release text that should not be copied forward.
