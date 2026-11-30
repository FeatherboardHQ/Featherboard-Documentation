# Troubleshooting

Start with the container status and logs:

```bash
docker compose ps
docker compose logs --tail=200 featherboard
```

Common checks:

- Confirm the `/data` volume is writable by the container.
- Confirm `PUBLIC_URL` matches the public address users visit.
- Confirm all SMTP variables are set together when email is enabled.
- Confirm all Stripe variables are set together when billing is enabled.
- Confirm the reverse proxy forwards requests to the configured container port.
- Confirm the SQLite database is backed up before changing versions.
