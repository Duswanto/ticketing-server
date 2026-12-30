# Topology

```mermaid
flowchart LR
    U[Everyday users] -->|HTTPS| CF[Cloudflare edge<br/>WAF + rate limit]
    CF -->|outbound-only tunnel| NG[Nginx public vhost<br/>127.0.0.1 only]
    A[Admins] -->|private overlay| NG2[Nginx private vhost<br/>full app + admin]
    NG --> PHP[PHP-FPM<br/>dedicated user]
    NG2 --> PHP
    PHP --> DB[(MariaDB<br/>127.0.0.1)]
    PHP --> WA[WhatsApp service<br/>non-root]
    PHP --> SMTP[SMTP email]
    TIMER[Reminder timer] --> PHP
    DB --> BKP[Local backup]
    BKP --> OFF[Encrypted offsite backup]
```

Redraw this diagram in draw.io or Lucidchart for the portfolio page if a
polished image is preferred; keep all names generic.
