# Configuration

Featherboard is configured with environment variables.

| Variable | Required when | Description |
| --- | --- | --- |
| `DATABASE_URL` | Never | SQLite connection string. Defaults to `sqlite:featherboard.db?mode=rwc`. |
| `PORT` | Never | Listening port. Defaults to `3000`. |
| `PUBLIC_URL` | Email or Stripe is enabled | Public HTTPS URL used for links and Stripe return URLs, for example `https://feedback.example.com`. |
| `SMTP_ADDRESS` | Email is enabled | SMTP server hostname. |
| `SMTP_PORT` | Email is enabled | SMTP server port. |
| `SMTP_USER` | Email is enabled | SMTP username. |
| `SMTP_PASSWORD` | Email is enabled | SMTP password. |
| `ALLOW_ORG_CREATION` | Never | Defaults to `false`. Set to `true` to allow the setup flow to create additional organizations after the first administrator exists. |
| `STRIPE_SECRET_KEY` | Stripe is enabled | Stripe secret API key. |
| `STRIPE_PRICE_ID` | Stripe is enabled | Recurring Stripe Price ID. |
| `STRIPE_WEBHOOK_SECRET` | Stripe is enabled | Stripe webhook signing secret. |

SMTP is enabled only when all four SMTP variables are configured. Stripe billing is enabled only when all three Stripe variables are configured.

On a fresh database, the setup flow uses the seeded `default` organization for the first organization and administrator. Once an administrator exists, the setup flow is disabled by default. Leave `ALLOW_ORG_CREATION` unset or set it to `false` for a single-organization self-hosted instance. Set `ALLOW_ORG_CREATION=true` only when the instance should allow additional organizations to be created through `/setup`.

GitHub OAuth credentials are configured per organization in the Featherboard settings rather than through global environment variables.
