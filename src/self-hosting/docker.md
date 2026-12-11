# Docker Compose

Create a `compose.yaml` file:

```yaml
services:
  featherboard:
    image: featherboard/featherboard:0.1.3
    environment:
      DATABASE_URL: sqlite:/data/featherboard.db?mode=rwc
      PORT: 3000
      PUBLIC_URL: https://feedback.example.com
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
