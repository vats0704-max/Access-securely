# Access Securely

Access Securely is being developed as a cross-platform remote desktop product for Android, Windows, macOS and Linux.

## Current build status
This repository currently contains the **dashboard/PWA and Electron shell prototype only**. It is not yet a working remote desktop app.

Implemented in this prototype:
- Responsive dashboard shell and installable PWA preview.
- Local device-label add/remove flow.
- Electron desktop shell for Windows, macOS and Linux.
- Context isolation, disabled Node integration, sandboxed renderer and narrow preload bridge.
- Packaging configuration for Windows NSIS, macOS DMG, Linux AppImage and DEB.

Not implemented yet:
- Real device enrollment or one-time pairing.
- Stable cryptographic device identity or secure key storage.
- Remote screen streaming or mouse/keyboard control.
- LAN/internet connectivity, NAT traversal or relay.
- Background host service or unattended access.
- Account-backed device registry or revocation service.

## Free/open-source development route
The planned remote-control foundation is the upstream [RustDesk client](https://github.com/rustdesk/rustdesk) plus [RustDesk Server OSS](https://github.com/rustdesk/rustdesk-server). RustDesk documents support for Android, Windows, macOS and Linux and uses the AGPL-3.0 license. See [official documentation](https://rustdesk.com/docs/en/).

**License warning:** AGPL-3.0 is a copyleft license, not unrestricted proprietary reuse. Before distributing a modified client or operating it as a network service, review and comply with its source-disclosure, attribution and other license obligations. Preserve upstream notices. Do not copy upstream code into this project until the compliance approach is clear. If the product must remain closed-source, obtain appropriate licensing advice and assess a commercial license or a separately implemented engine.

## Run the current prototype
Install Node.js LTS, then from this directory:

```bash
npm install
npm start
```

For Android PWA preview, host the `src` directory over HTTPS, open it in Chrome on Android, then choose **⋮ → Add to Home screen / Install app**. This is a web preview, not a native APK and not a background remote host.

## Desktop packaging
Run on the matching OS (or a configured CI runner):

```bash
npm run dist       # Windows (NSIS)
npm run dist:mac   # macOS (DMG)
npm run dist:linux # Linux (AppImage and DEB)
```

These commands describe the configured packaging targets; installers have not yet been built and tested on all platforms. macOS signing/notarization and Windows code signing are not configured.

## Requirements and roadmap
See [ROADMAP.md](ROADMAP.md) for milestones and [SECURITY.md](SECURITY.md) for security principles. A powered-off computer cannot accept a normal remote session. Wake-on-LAN is possible only where hardware, firmware and network support it.


## v0.5 desktop engine hand-off

The Electron desktop shell now detects a locally installed RustDesk client on Windows, macOS, and Linux and can launch it without shell interpolation. This is an optional hand-off only: Access Securely does not yet implement its own pairing protocol, unattended authorization, relay/signaling service, or embedded screen/control stream. Install RustDesk separately from its official project before testing this hand-off. The Android PWA remains a dashboard preview.
