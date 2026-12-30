# Features

## Ticket management

- Create, edit, reply, close, and reopen tickets with attachments and inline preview
- Status and priority filters, full-text search, CSV export, PDF view
- Structured numbering: department / sequence / project / month / year
- Fifteen required job types, from installation and troubleshooting to survey and training
- Project picker shows "code — description" to prevent wrong-project tickets

## People and access

- Roles: Admin, regular user, and read-only Viewer (sees all tickets, changes nothing)
- Staff can belong to multiple departments
- Department-addressed tickets notify all department members, deduplicated with assignees
- Forced password change for temporary passwords; TOTP MFA with recovery codes
- Login captcha with refresh, plus per-account and per-IP throttling

## Notifications

- WhatsApp: ticket created, reply, status change, internal messaging, reminders
- Email: same events with the full ticket history in the body
- Per-event recipient modes and message templates, including a job-type placeholder
- Reminder schedule H-7 to H-0, overdue repeats, workdays-only, quiet hours
- Delivery status (sent / failed / skipped) visible inside ticket detail

## Operations

- Twelve-page illustrated user guide linked from the app footer
- Daily local backup; encrypted offsite backup with retention and failure alert
- Restore packages with SHA-256 manifests; restore tested on a separate VM
- Five-minute public health check with alert on failure transition
- Version label in the UI, bumped with every feature release
