# Upgrades

Pin the Featherboard image to a release tag in production, for example:

```yaml
image: rafman/featherboard:0.1.0
```

To upgrade:

```bash
docker compose pull featherboard
docker compose up -d featherboard
docker compose logs -f featherboard
```

Featherboard applies pending database migrations during startup. Back up the database before upgrading and verify the application after the container becomes healthy.
