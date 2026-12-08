# Security policy

This is an unverified development snapshot. Keep the repository private until credentials, licensing and service integration have been reviewed.

- Never commit service signing credentials, local configuration, passwords, login codes, account sessions, QR payloads, Samsung signing keys, certificates, DUIDs or signed private builds.
- Report sensitive issues privately to the repository maintainer through an agreed private channel, not in public issues. No contact address is asserted in this snapshot.
- Redact diagnostics manually before sharing. URLs can contain secrets in paths as well as query strings; automatic redaction is not a guarantee.
- If credentials have previously been exposed, notify the credential owner and revoke or rotate them where applicable. Removing them from a new ZIP does not remove copies, Git history or prior builds.
- `config.local.js` and credential-bearing staged builds are ignored by Git, but remain readable on disk and extractable from client packages. Never distribute them.
- Review all changes and staged files before commits. Use a dedicated secret scanner and appropriate GitHub secret scanning/push protection where available.
