# Home Assistant Desktop for Windows

A small Windows tray application that opens a Home Assistant instance in an Electron window.

This fork targets Windows x64 only. It adds automatic recovery when Home Assistant or the network becomes temporarily unavailable.

## Features

- Open Home Assistant from the Windows notification area
- Save and switch between multiple Home Assistant instances
- Discover Home Assistant instances with Bonjour
- Automatically retry the connection after a network interruption
- Keep the tray menu, keyboard shortcut, fullscreen, and detached-window options

## Build

Requirements: Node.js and npm.

```powershell
npm install
npm run build-local-win
```

The Windows x64 installer is written to `dist`.

Tagged releases are built by GitHub Actions on Windows. Create a tag such as `v1.5.4` to build a release.

## Upstream

This is a Windows-focused fork of [iprodanovbg/homeassistant-desktop](https://github.com/iprodanovbg/homeassistant-desktop), itself based on [mrvnklm/homeassistant-desktop](https://github.com/mrvnklm/homeassistant-desktop).

## License

Licensed under the Apache License 2.0. See [LICENSE.md](LICENSE.md).
