# Backups and restores

The SQLite database is stored in the mounted `/data` directory. Back up the database while the application is stopped, or use a SQLite-aware backup procedure.

Treat the database backup as a secret. It contains each organization's configuration, including GitHub OAuth client secrets, so keep backups access-controlled and encrypted at rest when they leave the application host. Do not upload them to a public repository or a shared location without appropriate protection.

Example with Docker Compose:

```bash
docker compose stop featherboard
cp ./data/featherboard.db ./backups/featherboard-$(date +%Y-%m-%d).db
docker compose start featherboard
```

Keep backups on storage separate from the application host and periodically verify that a backup can be restored.
