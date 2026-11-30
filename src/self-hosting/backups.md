# Backups and restores

The SQLite database is stored in the mounted `/data` directory. Back up the database while the application is stopped, or use a SQLite-aware backup procedure.

Example with Docker Compose:

```bash
docker compose stop featherboard
cp ./data/featherboard.db ./backups/featherboard-$(date +%Y-%m-%d).db
docker compose start featherboard
```

Keep backups on storage separate from the application host and periodically verify that a backup can be restored.
