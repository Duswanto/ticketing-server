# Deployment Overview

The order below is the sequence that worked in production. Each stage was verified before the next began.

## Stage 1 — Base server

1. Create the VM and install Fedora Server.
2. Create an admin user; enable key-only SSH; disable password login.
3. Install Nginx, PHP-FPM, and MariaDB; enable SELinux enforcing.
4. Join the private overlay network and issue an HTTPS certificate for the private name.
5. Configure the host firewall: SSH and management only from the overlay zone.

## Stage 2 — Application

1. Deploy the ticketing app under a dedicated PHP-FPM pool and service user.
2. Create the database and a least-privilege application user.
3. Store uploads outside the web root with correct ownership and traverse permissions.
4. Verify as every role: Admin, regular user, and Viewer.

## Stage 3 — Notifications

1. Link a dedicated WhatsApp number as a linked device; run the service as a non-root user.
2. Configure SMTP for email; store credentials encrypted.
3. Enable reminders with workdays-only and quiet hours.
4. Test with real tickets and confirm delivery logs, not just API responses.

## Stage 4 — Audit before public exposure

Do not publish first and harden later. Run the audit in the companion repository
*Hardening Security on a Local Server*, then expose through an outbound-only tunnel
with WAF and rate limiting. Keep admin endpoints private-only.

## Stage 5 — Backup and restore test

1. Schedule daily local backup with retention.
2. Add an encrypted offsite copy; keep the decryption key off the server.
3. Restore onto a separate VM and verify login, roles, counts, and safety settings
   (notifications off on the test copy).
4. Package releases as restore archives with SHA-256 manifests.

## Stage 6 — Rollout

1. Publish the illustrated user guide inside the app.
2. Force temporary-password changes on first login.
3. Announce only after management review of project codes and descriptions.
