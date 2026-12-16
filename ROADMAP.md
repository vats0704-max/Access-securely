# Access Securely — implementation roadmap

## Product target
One authorized remote-access product across Android, Windows, macOS and Linux. A device is enrolled with explicit local approval, keeps a stable identity across reboot, and can be revoked by its owner. LAN and internet sessions use the same authorization policy. Remote sessions show a visible indicator and can be ended locally at any time.

## Engineering decision (2026-12-16)
Use the upstream RustDesk open-source client and RustDesk Server OSS as the remote desktop transport/control foundation instead of attempting to write screen capture, codecs, input injection, NAT traversal and relay from scratch. RustDesk upstream currently lists Android, Windows, macOS and Linux support and is licensed AGPL-3.0. This makes an open-source fork the realistic zero-license-fee route.

Upstream references:
- Client: https://github.com/rustdesk/rustdesk
- OSS server: https://github.com/rustdesk/rustdesk-server
- Documentation: https://rustdesk.com/docs/en/

## License condition
AGPL-3.0 is not public domain and does not mean unrestricted proprietary reuse. If Access Securely distributes a modified client or offers it as a network service, we must review and comply with AGPL-3.0 source-disclosure and notice obligations for the covered work. Preserve upstream copyright and license notices. Do not copy upstream source into this repository until the license and compliance approach is accepted. A closed-source commercial product may require a separate commercial license or a different implementation.

## Milestones

### M0 — project foundation (current)
- Keep the existing branded dashboard prototype.
- Record upstream engine decision and licensing obligations.
- Define enrollment, device identity, authorization, revocation and session safety requirements.

### M1 — upstream fork and reproducible builds
- Fork the official client and OSS server repositories.
- Preserve upstream history and license files.
- Build official upstream unchanged on CI for Android, Windows, macOS and Linux.
- Record exact upstream commit and build provenance.

### M2 — Access Securely identity and pairing
- Add an account/device registry service.
- Generate a cryptographically random device keypair on each enrolled device.
- Store private keys in Android Keystore, Windows DPAPI/Credential Manager, macOS Keychain, and Linux Secret Service where available.
- Pair by short-lived QR/code challenge; require explicit approval on the host device.
- Revoke a device by invalidating its registry authorization and rotating credentials.

### M3 — session security and presence
- Use authenticated rendezvous and relay configuration.
- Keep LAN direct-connect as an optimization, never as an authorization bypass.
- Require fresh session authorization, end-to-end encryption, visible active-session UI and local disconnect control.
- Log device enrollment, revocation and session start/end without storing screen contents.

### M4 — unattended access (opt-in)
- Require an explicit local opt-in and clear persistent indicator/settings.
- Start a host service on boot only after installation and authorization.
- Provide local disable, revoke-all and uninstall paths.
- Never attempt to access a powered-off machine; Wake-on-LAN is optional and hardware/network dependent.

### M5 — validation and release
- Test direct LAN, internet P2P and relay fallback.
- Test reboot persistence, revoked-device rejection, key rotation and simultaneous sessions.
- Test platform permission prompts, sleep/wake and upgrade/uninstall behavior.
- Sign installers where signing credentials are available; document unsigned-build warnings otherwise.

## Current implementation status
The current Access Securely project is a dashboard/PWA and Electron shell prototype. It stores local device labels only. It does not yet pair devices, issue stable cryptographic identities, run a host service, stream a screen, inject remote input, or connect over LAN/internet. Installer scripts are packaging configuration, not proof of tested installers. This roadmap does not claim those features are implemented.


## v0.5 completed foundation
- Added native RustDesk client detection for Windows/macOS/Linux.
- Added a safe IPC bridge to launch the installed client (no shell command interpolation).
- Added a visible UI status and explicit disclosure that this is a hand-off, not embedded remote control.

## Next engineering milestone
Replace the external hand-off with a maintained RustDesk integration strategy, including license review, pairing/auth design, server deployment, Android native client strategy, and end-to-end security tests.
