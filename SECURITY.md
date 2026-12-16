# Security policy — Access Securely

## Security principles
- Remote access is permitted only for explicitly enrolled devices and authorized users.
- First-time enrollment requires a visible approval action on the device being enrolled.
- LAN discovery must never bypass authentication or authorization.
- Private device keys must be generated locally and stored using platform secure storage where available.
- Sessions must be encrypted, visibly indicated on the host, and terminable locally.
- Revocation must invalidate future sessions; short-lived session credentials should limit existing-session exposure.
- Unattended access must be an explicit opt-in with a persistent setting and clear disable/revoke controls.

## Threats to test
- Stolen account credentials
- Replayed or guessed pairing codes
- Cloned device identifiers
- Revoked devices attempting reconnection
- Malicious LAN peers and relay impersonation
- Local user attempting to hide an active session
- Secrets accidentally written to logs or crash reports

## Reporting
Do not put real credentials, private keys, pairing codes or sensitive host details in public issues. Until a dedicated security contact is published, report suspected vulnerabilities privately to the repository owner.

## Current prototype limitation
The current dashboard only saves device labels locally. It is not a secure remote-access implementation and must not be used to expose a computer to remote control.
