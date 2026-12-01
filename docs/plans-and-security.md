# Plans, Local Encryption & Team Sync Security

Canonical pricing page: <https://moordeck.com/pricing>

---

## Plans Overview (USD)

| Tier | Price | Workspaces | Seats / Devices | Key Capabilities |
|---|---|---|---|---|
| **Free** | \$0 | 5 local | 1 seat / 1 device | Zero-login local disk encryption, 1-window MCP, Local API & CLI |
| **Founding Solo Pass** | \$79 one-time (first 200 seats; regular \$129) | 100 local | 1 seat / 1 active desktop | Unlimited MCP & Local API concurrency, API workspace creation, bulk import/export, \$79 credit toward annual Pro/Team upgrade |
| **Pro** | \$9/mo billed annually (\$108/yr) or \$12/mo monthly | 100 cloud (+\$10/100 packs) | 1 user / 3 devices | Cross-device envelope-encrypted cloud sync, 30-day cloud recycle bin, unlimited MCP & Local API |
| **Team** | \$29/mo billed annually (\$348/yr) or \$39/mo monthly | 500 cloud (+\$15/500 packs) | 5 seats (+\$5/seat/mo) | Team role management, email pre-invite onboarding, exclusive lease locks, 30-day cloud recycle bin |

---

## Security & Privacy Model

1. **Local Disk Encryption**: Workspace metadata, browser cookies, and proxy credentials remain encrypted on local workstation disk by default. Free users run offline without creating a cloud account.
2. **Envelope-Encrypted Cloud Sync**: When Pro or Team cloud synchronization is enabled, checkpoints and credentials are encrypted using team-scoped envelope encryption before storage, and cloud workspaces retain OS-platform binding to preserve hardware and font consistency.
3. **Exclusive Lease Locks**: In Team workspaces, launching a synced workspace acquires an exclusive lease lock while teammates observe real-time active holder status, preventing accidental simultaneous multi-user opens.
4. **Passwordless Cloud Authentication**: Workspace login uses Google OAuth 2.0 PKCE or 6-digit Email verification codes at <https://moordeck.com/login>; desktop authorization uses loopback PKCE at <https://moordeck.com/auth/desktop>.
5. **Release Integrity**: Desktop installers, auto-updaters, and signed isolated Chromium kernels carry cryptographic signatures and published SHA-256 checksums on <https://moordeck.com/download> and [moordeck/releases](https://github.com/moordeck/releases).
