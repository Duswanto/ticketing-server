# Lessons Learned

- **Verify from the affected seat.** Admin tests passed while regular users and
  the Viewer role still had a search bug. Every role gets its own test pass.
- **Hardening has side effects.** A permission change silently broke attachment
  uploads; the fix was a traverse-only ACL, verified with a real ticket.
- **Cached assets hide new features.** The MFA field was missing because of a
  stale cached script; server-render critical fields and cache-bust assets.
- **Notifications need logs.** "Sent" from an API is not proof; delivery status
  inside ticket detail settled every dispute.
- **Department addressing is a feature, not a label.** Tickets sent to a
  department must notify its members, deduplicated against the assignee.
- **Restore tests beat backup schedules.** The restore was proven on a separate
  VM with notifications safely disabled.
