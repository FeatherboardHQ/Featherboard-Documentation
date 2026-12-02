# Reverse proxy and TLS

For production, keep Featherboard's application port private and put it behind a reverse proxy. The reverse proxy owns the public HTTPS endpoint, obtains and renews the TLS certificate, and forwards requests to Featherboard over the local network.

The public hostname must resolve to the reverse proxy, not directly to the application container.

## Configure the public URL

Set `PUBLIC_URL` to the exact HTTPS address users will visit:

```yaml
environment:
  PUBLIC_URL: https://feedback.example.com
```

This value is used to generate login links, notification links, and Stripe Checkout return URLs. Do not set it to the internal container address or to an HTTP URL in production.

## Proxy mapping

The proxy should forward the public hostname to the Featherboard container's HTTP port. For a host-published Compose port, that might be:

```text
https://feedback.example.com → http://127.0.0.1:3005
```

If the reverse proxy runs in the same Docker network, it can instead target:

```text
http://featherboard:3000
```

Forward the original host and scheme headers so the upstream application and any supporting middleware have the request context:

```text
Host
X-Real-IP
X-Forwarded-For
X-Forwarded-Proto
```

## Nginx example

This example assumes Featherboard is published on `127.0.0.1:3005` and that certificates are managed by the host:

```nginx
server {
    listen 80;
    server_name feedback.example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name feedback.example.com;

    ssl_certificate     /etc/letsencrypt/live/feedback.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/feedback.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3005;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Use your proxy's certificate-management procedure rather than copying this certificate path literally.

## Caddy example

Caddy obtains and renews a certificate automatically when DNS and firewall rules are correct:

```caddyfile
feedback.example.com {
    reverse_proxy 127.0.0.1:3005
}
```

## Synology Container Manager

For a Synology deployment using the example Compose file:

1. Point the public DNS record for the hostname at the Synology's public address.
2. Keep Featherboard published on its local port, such as `3005:3000`.
3. In DSM, open **Control Panel → Login Portal → Advanced → Reverse Proxy**.
4. Create a rule with the public HTTPS hostname as the source and `127.0.0.1:3005` as the destination.
5. Attach a certificate for the hostname under **Control Panel → Security → Certificate**.
6. Redirect HTTP to HTTPS at the reverse proxy.
7. Set `PUBLIC_URL` to the HTTPS hostname and recreate the container.

Do not expose the application port directly to the internet once the reverse proxy is working. Restrict it to the local host or LAN where possible.

## Verify the proxy

Check the public response and follow redirects:

```bash
curl -I https://feedback.example.com/healthz
```

Then verify a real browser session, login link, and email link. A successful proxy test should show the HTTPS hostname throughout the browser flow, not an internal IP, port, or HTTP URL.
