# Architecture

## Design goals

- One small VM that is easy to back up, restore, and audit.
- Everyday access from anywhere without opening inbound ports.
- Administration only from the private overlay network.
- Notifications that reach people where they already are (WhatsApp and email).
- No single component running with more privilege than it needs.

## Components

| Component | Role | Hardening notes |
| --- | --- | --- |
| Fedora Server VM | Host operating system | SELinux enforcing, key-only SSH |
| Nginx | Reverse proxy and static files | Separate public/private vhosts, rate limits |
| PHP-FPM | Application runtime | Dedicated pool and service user, `open_basedir` |
| MariaDB | Ticket data | Bound to 127.0.0.1 only |
| WhatsApp service | Linked-device notifications | Non-root user, systemd sandboxing |
| Reminder timer | H-1/H-0/overdue reminders | Workdays and quiet hours configurable |
| Cloudflare Tunnel | Public ingress | Outbound-only; no inbound NAT |
| Tailscale | Private admin access | HTTPS certificates for the private name |
| Backup jobs | Local + encrypted offsite | Checksums, retention, failure alerts |

## Request flow

1. A user opens the public HTTPS name. Cloudflare applies WAF and login rate limiting.
2. The tunnel forwards to a loopback-only Nginx vhost. Admin endpoints return 403 on this vhost.
3. Nginx passes PHP requests to the dedicated PHP-FPM pool.
4. The app reads/writes MariaDB on localhost and stores attachments outside the web root.
5. Ticket events enqueue WhatsApp and email notifications; the response returns before sending completes.
6. Admins use the private overlay name, which serves the full application including master data and settings.

## Data model highlights

- Users with roles (Admin, User, Viewer) and multi-department membership
- Departments, clients, and projects with codes and descriptions
- Tickets with job type, priority, status, assignees, target department, and due date
- Replies, attachments, event log, WhatsApp log, and email log per ticket
- Settings stored as JSON for notification templates and schedules

## Why these choices

- **Self-hosted VM:** full control, no per-seat SaaS cost, works with office network constraints.
- **PHP + MariaDB:** simple to operate, fast enough for office scale, easy restore.
- **Tunnel instead of NAT:** the server never listens publicly; the edge absorbs abuse.
- **Overlay network for admin:** strong identity boundary without a traditional VPN concentrator.
- **WhatsApp + email:** WhatsApp for speed, email for the complete record.
