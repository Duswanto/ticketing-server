# Verification Output (Examples)

Sanitized example outputs showing what was checked. Values are illustrative.

```text
$ curl -I https://ticketing.example.invalid/login
HTTP/2 200

$ curl -I https://ticketing.example.invalid/admin
HTTP/2 403

$ curl -I https://ticketing.example.invalid/adminer.php
HTTP/2 404

$ ss -tlnp | grep -E '3306|8080'
LISTEN 127.0.0.1:3306   # database, localhost only
LISTEN 127.0.0.1:8080   # public vhost behind tunnel

$ systemctl is-active nginx php-fpm mariadb whatsapp-service
active
active
active
active
```

Functional checks were done in the browser as Admin, regular user, and Viewer:
login, forced password change, MFA, ticket creation with attachment, WhatsApp
and email delivery, department notification, and read-only Viewer behaviour.
