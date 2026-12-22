# Security Policy & Threat Model

`tailscale-remote` grants an AI agent or CLI client UI automation (Accessibility) and optional `uid 2000` shell execution (Shizuku) over an Android device. Because the blast radius is high, security boundaries are explicit and intentional.

## Trust Boundaries

1. **Private Overlay Network Only (No Public Exposure)**
   - The phone initiates an **outbound** WSS connection to the host over Tailscale. No inbound ports are opened on the phone or on the public internet.
   - Because `server.py` does not enforce per-client application tokens, **Tailscale ACLs are the primary network authentication boundary**. Restrict TCP `8765` and `8080` strictly to trusted personal devices.
2. **Explicit Danger-Command Gate (`shell`)**
   - Arbitrary `shell` execution is **locked by default** on the Android client (`chkDanger` in `MainActivity`). It must be explicitly unlocked on the physical device UI.
   - All structured commands (`am`, `settings`, `appops`, `dumpsys`, `input`, `grant`, `revoke`, `install`, `uninstall`) shell-escape arguments before execution to prevent command injection.
3. **Bounded Auto-Recovery (`ShizukuRecovery`)**
   - Recovery refuses to run while the screen is locked (`fail: 设备处于锁屏状态`), never guesses Wi-Fi passwords, never modifies system settings values directly, and caps retries per boot.
4. **Scoped File Push (`put`)**
   - Remote file transfers are restricted to `/data/local/tmp` and `/sdcard` destinations.
5. **Agent Guardrails**
   - See [`skills/remote-phone-control/SKILL.md`](skills/remote-phone-control/SKILL.md) for agent-level red lines (no financial/payment confirmation, no credential exfiltration, user confirmation before destructive actions).

## Known Limitations

- **Debug TLS Trust**: The debug Android build trusts self-signed certificates on the Tailscale WSS endpoint. For production or multi-user deployments, pin the server certificate or use Tailscale HTTPS certificates.
- **Shizuku Privilege Scope**: Granting Shizuku permission is equivalent to granting `adb shell` access to this app. Only enable Shizuku on personal test/controlled devices.

## Reporting a Vulnerability

Please open a private security advisory on GitHub or contact the maintainer directly before disclosing security issues publicly.
