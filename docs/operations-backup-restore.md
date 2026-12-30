# Operations, Backup, and Restore

## Routine operations

- Health check every five minutes against the public endpoint; alert only on failure transition.
- Daily check that the public edge addresses still match internal DNS records.
- Patch window scheduled deliberately; nothing auto-installs on production.
- Before stopping any live service: name each service, expected downtime, and how restart will be verified; get explicit approval for that exact scope.

## Backup layers

| Layer | Schedule | Retention | Notes |
| --- | --- | --- | --- |
| Local backup | Daily | 7 days | App code, database dump, uploads, config |
| Encrypted offsite | Daily after local | 7 newest + weekly to 28 days | Decryption key kept off-server |
| Release restore package | Per release | Latest + manifest | SHA-256 verified before sync |

## Restore procedure (summary)

1. Provision a clean VM with the same stack versions where possible.
2. Verify the package checksum against its manifest.
3. Restore code, database, uploads, and configuration.
4. Recreate service users, PHP-FPM pool, and directory permissions including ACLs.
5. Disable WhatsApp and reminder timers on any test copy.
6. Verify redirects, login, role behaviour, record counts, and deny rules.
7. Only then switch traffic or declare the restore successful.

## Lessons learned

- A blanket deny rule on a config directory broke application endpoints; deny only the sensitive include files.
- Hardening changed directory permissions and silently broke attachment uploads; verify uploads as the PHP-FPM user after any permission change.
- Never print password hashes or secrets in terminal output during audits.
- Test copies must never send real notifications: WhatsApp off, no session, timers disabled.
