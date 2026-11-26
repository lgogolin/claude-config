# Security Guidelines

## Secret Management

- NEVER hardcode secrets in source code
- ALWAYS use environment variables or a secret manager
- Validate that required secrets are present at startup
- Rotate any secrets that may have been exposed

## Remote Access

- ALWAYS ask the user before connecting to any host over SSH (`ssh`, `scp`, `sftp`, `rsync`), even for read-only commands
- Ask again for each new host or new purpose; one approval does not cover the next connection
- Prefer data already available locally (repos, docs, `dig`, `kubectl`) before proposing SSH
