# Verification Results

Each claim below was checked from the seat of the affected user, not only from the server shell.

| Check | Result |
| --- | --- |
| Public login from outside the office | Works, with captcha |
| Database admin tool from public internet | Not reachable (404) |
| Backup path from public internet | Blocked (403) |
| Admin endpoints from public internet | Blocked (403), even with valid admin credentials |
| Admin login via private overlay with MFA | Works |
| Regular user forced password change | Enforced, then normal access |
| Viewer role | Sees all tickets, read-only |
| WhatsApp + email on ticket creation | Delivered and logged |
| Department-only ticket | All department members notified, deduplicated |
| Restore on separate VM | Successful, notifications safely disabled on the copy |
| Attachment upload after ACL fix | Real ticket created; both notifications delivered |
| Health check | Alerts on failure transition, silent when normal |
