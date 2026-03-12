# Deployment

[Home](https://github.com/haoxiang-xu/PuPu/wiki/Home) | [To Developer](https://github.com/haoxiang-xu/PuPu/wiki/To-Developer) | [Setup](https://github.com/haoxiang-xu/PuPu/wiki/Setup) | [Architecture](https://github.com/haoxiang-xu/PuPu/wiki/Architecture)

Build on the target operating system. PuPu packages Electron plus a platform-specific Miso sidecar, so you should not assume one host can produce production-ready artifacts for every other host.

## Build Order

The build pipeline is:

1. Prepare the app version with `npm run version:prepare-build`
2. Build the platform-specific `miso-server`
3. Build the React web bundle
4. Run `electron-builder`

The composite `build:electron:*` scripts already follow that order. Use the lower-level steps only when debugging packaging.

## Common Prerequisites

Before packaging any platform:

```bash
export MISO_SOURCE_PATH=/absolute/path/to/miso
npm install
```

Optional cleanup:

```bash
rm -rf dist
```

Windows PowerShell equivalent:

```powershell
$env:MISO_SOURCE_PATH="C:\absolute\path\to\miso"
npm install
Remove-Item -Recurse -Force dist -ErrorAction SilentlyContinue
```

## Platform Commands

### macOS

Apple Silicon:

```bash
npm run build:electron:mac
```

Intel:

```bash
npm run build:electron:mac:intel
```

Expected output locations:

- `dist/PuPu-<version>-arm64.dmg`
- `dist/PuPu-<version>-arm64-mac.zip`
- `dist/mac-arm64/PuPu.app`

Intel builds use the corresponding `x64` output paths.

### Windows

Use Command Prompt or PowerShell as Administrator.

Unsigned local build:

```powershell
npm run pack:win:unsigned
```

Signed build:

```powershell
$env:WIN_CSC_LINK="C:\path\to\codesign.pfx"
$env:WIN_CSC_KEY_PASSWORD="your_password"
npm run pack:win
```

Expected output locations:

- `dist/PuPu Setup <version>.exe`
- `dist/win-unpacked/PuPu.exe`

If `electron-builder` cannot create symbolic links because the shell lacks the required privilege:

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\electron-builder\Cache\winCodeSign"
npm run pack:win
```

### Linux

```bash
npm run build:electron:linux
```

Expected output locations:

- `dist/` will contain the generated `.AppImage`
- `dist/` will contain the generated `.deb`

The exact filenames come from the active Electron Builder packaging config and version, so prefer checking `dist/` instead of hardcoding an old release number.

## Miso Sidecar Packaging

Lower-level sidecar build commands:

```bash
npm run build:miso:mac
npm run build:miso:mac:intel
npm run build:miso:linux
```

Windows:

```powershell
npm run build:miso:win
```

Useful facts:

- The shell build entrypoint is `miso_runtime/scripts/build_miso_server.sh`
- The Windows entrypoint is `miso_runtime/scripts/build_miso_server.ps1`
- The default Miso source is `../miso`
- The sidecar build venv is `.venv-miso-build`
- `MISO_BUILD_SKIP_INSTALL=1` skips dependency install when that venv is already prepared
- Packaged binaries land under `miso_runtime/dist/<platform>/`

## Release Notes For Developers

- `build:electron:*` scripts already include `build:miso:*` and `build:web`
- `package.json` currently publishes to the GitHub repo `haoxiang-xu/PuPu`
- Electron Builder targets are:
  - macOS: `dmg`, `zip`
  - Windows: `nsis` on `x64`
  - Linux: `AppImage`, `deb`
- In-app updates are supported only on packaged macOS and Windows builds

## Release Checklist

- [ ] Build on the target OS, not a random host
- [ ] Verify `MISO_SOURCE_PATH` or `../miso` points to a valid source checkout
- [ ] Confirm Python `3.12.x` is available for sidecar packaging
- [ ] Run the matching `build:electron:*` command
- [ ] Verify `miso_runtime/dist/<platform>/miso-server` or `miso-server.exe` exists
- [ ] Verify the packaged app launches and Miso reaches `ready`
- [ ] Smoke test chat, settings, and `/mini`
- [ ] For macOS or Windows packaged builds, verify update UI behavior if the release depends on it
- [ ] Do not copy old `README` release numbers into new documentation or release notes
