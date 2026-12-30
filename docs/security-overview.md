# Security Overview

Security was treated as a release gate, not an afterthought. The full audit and
hardening case study lives in the companion repository
*Hardening Security on a Local Server*. Summary of controls on this server:

- No inbound public ports; public access through an outbound-only tunnel
- WAF managed rules and login rate limiting at the edge
- Admin endpoints return 403 publicly; administration only via the private overlay
- TOTP MFA for admin, forced temporary-password change for users
- Captcha plus login throttling per account and per IP
- Dedicated PHP-FPM pool/user; database bound to localhost
- WhatsApp service non-root with systemd sandboxing
- Database admin tool and demo apps private-only; backup files outside the web root
- Encrypted offsite backup, restore-tested; health monitoring with alerts
- Key-only SSH, host firewall zones, SELinux enforcing
