# Configuration

Featherboard is configured with environment variables.

| Variable | Required when | Description |
| --- | --- | --- |
| `DATABASE_URL` | Never | SQLite connection string. Defaults to `sqlite:featherboard.db?mode=rwc`. |
| `PORT` | Never | Listening port. Defaults to `3000`. |
| `PUBLIC_URL` | Email or Stripe is enabled | Public base URL used for links and Stripe return URLs. |
| `SMTP_ADDRESS` | Email is enabled | SMTP server hostname. |
| `SMTP_PORT` | Email is enabled | SMTP server port. |
| `SMTP_USER` | Email is enabled | SMTP username. |
| `SMTP_PASSWORD` | Email is enabled | SMTP password. |
| `STRIPE_SECRET_KEY` | Stripe is enabled | Stripe secret API key. |
| `STRIPE_PRICE_ID` | Stripe is enabled | Recurring Stripe Price ID. |
| `STRIPE_WEBHOOK_SECRET` | Stripe is enabled | Stripe webhook signing secret. |

SMTP is enabled only when all four SMTP variables are configured. Stripe billing is enabled only when all three Stripe variables are configured.

GitHub OAuth credentials are configured per organization in the Featherboard settings rather than through global environment variables.
