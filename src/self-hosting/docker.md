# Docker Compose

Create a `compose.yaml` file:

```yaml
services:
  featherboard:
    image: featherboard/featherboard:0.1.4
    environment:
      DATABASE_URL: sqlite:/data/featherboard.db?mode=rwc
      PORT: 3000
      PUBLIC_URL: https://feedback.example.com
      # Configure all four SMTP variables to enable email login and /setup.
      SMTP_ADDRESS: ${SMTP_ADDRESS}
      SMTP_PORT: ${SMTP_PORT:-587}
      SMTP_USER: ${SMTP_USER}
      SMTP_PASSWORD: ${SMTP_PASSWORD}
      # Additional organizations are disabled by default after first setup.
      ALLOW_ORG_CREATION: ${ALLOW_ORG_CREATION:-false}
    ports:
      - "3000:3000"
    volumes:
      - ./data:/data
    restart: unless-stopped
```

Start the application:

```bash
docker compose up -d
```

Check its status and logs:

```bash
docker compose ps
docker compose logs -f featherboard
```

The database is created and migrations are applied automatically on first startup.

The SMTP variables are required for the initial administrator setup, email login, and email notifications. Create a `.env` file next to `compose.yaml` with values such as:

```dotenv
SMTP_ADDRESS=smtp.example.com
SMTP_PORT=587
SMTP_USER=featherboard@example.com
SMTP_PASSWORD=replace-with-your-smtp-password
```

Do not commit `.env` or place passwords directly in a public Compose file. See [Configuration](configuration.md) for the complete environment-variable reference and [SMTP email](smtp.md) for provider setup.

After starting the container, open `/setup` to create the first organization and administrator. If SMTP is not configured, `/setup` is intentionally unavailable and the email login flow cannot be used.

GitHub OAuth is configured separately for each organization after sign-in. Follow the [GitHub OAuth login guide](github-oauth.md) for the generated callback URL and Site settings instructions.
