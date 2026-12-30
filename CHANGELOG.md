# Changelog

All notable milestones of the ticketing server, from first build to the current release.

## v2.3.4 — Multi-department staff
- Master Users department field became checkboxes; one staff member can belong to several departments.
- Multi-department staff receive notifications and can view tickets for all their departments.
- Restore package refreshed with SHA-256 manifest and synced offsite.

## v2.3.3 — Department notifications
- Target-department members receive WhatsApp and email like the assignee, deduplicated.
- Reminders (H-1, H-0, overdue) also reach department members.

## v2.3.2 — Master data ordering
- Clients sorted by name; projects sorted by client then project code; clearer add buttons.

## v2.3.1 — Project descriptions
- Project description column; ticket forms show "code — description".

## v2.3.0 — Structured ticket numbering
- Number format: department code, per-department sequence, project code, month, year.
- Twelve-page illustrated lay-user guide published in the app footer.

## v2.2.x — Email notifications
- SMTP email with full ticket history, delivery log, and admin test tools.
- Search fixed for regular users and the Viewer role.

## v2.1.x — Job types and Viewer role
- Fifteen required job-type categories across list, detail, PDF, filter, and CSV.
- Read-only Viewer role for management oversight of all tickets.
- WhatsApp delivery status shown inside ticket detail.

## v2.0 — New application and notifications
- Ticketing v2 became the root of the private HTTPS domain; legacy app stayed LAN-only.
- WhatsApp automation live: created/reply/status/messaging events plus reminders.
- Public exposure after security audit: outbound-only tunnel, WAF, rate limiting, MFA, admin paths private-only, encrypted offsite backup, five-minute health check.

## v1.x — Server foundation
- Fedora Server VM as the first office project and web-app testbed.
- Key-only SSH, Nginx, PHP-FPM, MariaDB, private overlay access with HTTPS.
- Daily backup with retention; restore procedure documented and tested.

## Operational fix (after v2.3.4)
- Attachment uploads failed because hardening had not granted the PHP-FPM user traverse permission on the upload parent directory. Fixed with a traverse-only ACL, no restart, verified end-to-end with a real ticket and both notification channels.
