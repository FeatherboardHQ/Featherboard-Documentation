# SMTP email

To enable login links, magic codes, notifications, and billing emails, configure all SMTP variables:

```yaml
environment:
  SMTP_ADDRESS: mail.example.com
  SMTP_PORT: 587
  SMTP_USER: featherboard@example.com
  SMTP_PASSWORD: replace-with-a-secret
  PUBLIC_URL: https://feedback.example.com
```

Keep SMTP credentials in the deployment host's secret store or protected environment file. Do not commit them to `compose.yaml` or source control.
