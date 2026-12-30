# Ticketing Server

A production internal ticketing system built and operated on a self-hosted Linux server, from the first virtual machine to the current release (v2.3.4). It replaced informal work tracking with structured tickets, role-based access, WhatsApp and email notifications, reminders, reporting, and tested backup/restore procedures.

> This repository is a sanitized portfolio case study. It documents the architecture, build journey, features, operations, and verification results. Production source code, credentials, internal addresses, user data, and ticket contents are intentionally not included.

## Problem and solution

Work requests were difficult to trace across departments: who requested what, who owned it, what type of work it was, and when it was due. The solution is a web-based ticketing application running on a dedicated Fedora Server VM, reachable securely from the office network, over a private overlay network for administration, and through a hardened public endpoint for everyday users.

## Key features

- Ticket lifecycle with status, priority, due dates, replies, attachments, and full history
- Structured ticket numbering by department, project, month, and year
- Fifteen required job types (installation, troubleshooting, maintenance, survey, support, and more)
- Role-based access: Admin, regular users, and a read-only Viewer role for management oversight
- Multi-department staff membership; target-department members are notified like assignees
- WhatsApp notifications and reminders (H-1, H-0, overdue) with per-event templates and quiet hours
- Email notifications with full ticket history; WhatsApp messages stay short by design
- Search, filters, CSV export, PDF ticket view, and a 12-page illustrated user guide
- Login captcha, per-account throttling, forced temporary-password change, and TOTP MFA
- Daily local backup plus encrypted offsite backup with a tested restore

## Tech stack

| Layer | Technology |
| --- | --- |
| Operating system | Fedora Server (virtual machine) |
| Web server | Nginx |
| Application | PHP 8.5 with a dedicated PHP-FPM pool and service user |
| Database | MariaDB (localhost-only) |
| Messaging | Node.js WhatsApp linked-device service (non-root, systemd-hardened) |
| Email | SMTP with encrypted stored credentials |
| Private access | Tailscale overlay network with HTTPS certificates |
| Public access | Cloudflare Tunnel (outbound-only) with WAF and rate limiting |
| Backup | Scheduled local backup, encrypted offsite copy, SHA-256 manifests |

## Architecture

```text
Everyday users ──HTTPS──> Cloudflare edge (WAF + rate limit)
                              │ outbound-only tunnel
                              v
Admins ──Tailscale──> Nginx ──┬─ public vhost (loopback only, admin paths blocked)
                              └─ private vhost (full application + admin)
                                      │
                          PHP-FPM (dedicated user) ── MariaDB (127.0.0.1)
                                      │
                    WhatsApp service (non-root) + SMTP email + reminder timer
```

Details: [docs/architecture.md](docs/architecture.md)

## Project journey

1. **Server foundation** — Fedora Server VM, key-only SSH, Nginx, PHP-FPM, MariaDB, private HTTPS via Tailscale.
2. **Application v2** — new ticketing app moved to the root of the private domain; the legacy app kept on the LAN during transition.
3. **Notifications** — WhatsApp automation went live, then email with full history.
4. **Security hardening** — public exposure only after a full audit: tunnel, WAF, MFA, admin isolation, encrypted offsite backup. See the companion repository *Hardening Security on a Local Server*.
5. **Feature growth** — job types, Viewer role, structured numbering, project descriptions, department notifications, multi-department staff.
6. **Operations** — restore packages with checksums, a lay-user guide, health checks, and incident fixes verified from the affected user's seat.

Full timeline: [CHANGELOG.md](CHANGELOG.md) · Features: [docs/features.md](docs/features.md)

## Results and verification

- Restore test on a separate VM completed successfully, including login, role checks, and notification-disabled safety settings on the test copy.
- Public endpoint verified from outside: login works; database admin tool and backup paths are not reachable.
- Attachment upload failure after hardening was root-caused (missing directory traverse permission for the PHP-FPM user), fixed without downtime, and verified with a real ticket plus WhatsApp and email delivery.
- Department-addressed tickets now notify every department member, deduplicated against the assignee.

Verification notes: [docs/verification.md](docs/verification.md)

## Repository structure

```text
ticketing-server/
├── README.md
├── CHANGELOG.md
├── SECURITY.md
├── .gitignore
├── .env.example          # variable names only, no values
├── docs/                 # architecture, features, deployment, operations
├── configs/              # sanitized configuration examples
├── images/               # screenshot checklist (add redacted images here)
```

## Deployment overview

This is a case-study repository, not a one-click installer. The build order that worked in production is documented in [docs/deployment.md](docs/deployment.md): base server → private access → application → notifications → audit → public exposure → backup/restore test → user guide.

## Topology, verification, and lessons

- [Topology diagram](docs/topology.md)
- [Verification output examples](docs/verification-output.md)
- [Lessons learned](docs/lessons-learned.md)

## Screenshots

Redacted screenshots belong in [images/](images/README.md). Internal addresses, names, ticket contents, and phone numbers must be masked before publishing.

## Author

Duswanto — IT infrastructure, automation, and data dashboards.
[GitHub](https://github.com/duswanto) · [Portfolio](https://danto-portfolio.iternal-work.workers.dev/)
