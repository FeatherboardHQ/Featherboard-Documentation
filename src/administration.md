# First-run administration

After the container is running and email is configured, complete the initial setup from the public Featherboard URL.

## Create the first organization

Open:

```text
https://feedback.example.com/setup
```

The setup flow has two steps:

1. Enter the organization name. This is shown on the feedback board and in the application layout.
2. Choose the organization URL slug. Use 3–63 lowercase letters, numbers, and single hyphens, for example `acme`.
3. Enter the first administrator's email address.
4. Select **Send sign-in link**.

Featherboard sends a setup confirmation email to that address. On a fresh database, the link renames the seeded `default` organization, creates the first user as an administrator, signs the user in, and redirects to the organization board:

```text
https://feedback.example.com/acme
```

The setup email requires both a working SMTP configuration and `PUBLIC_URL`. If `/setup` is unavailable or the email is not delivered, check the [SMTP configuration](self-hosting/smtp.md), container logs, and the public URL.

After the first administrator has been created, `/setup` is disabled by default. To allow the setup flow to create additional organizations, set `ALLOW_ORG_CREATION=true` in the server environment. Keep this disabled for a typical single-organization self-hosted instance.

## Sign in

Administrators and users sign in from the organization URL:

```text
https://feedback.example.com/acme/login
```

Email login sends a one-time confirmation code and link. The code can be pasted into the confirmation page, or the link can be opened directly. Codes expire after five minutes and can only be used once.

GitHub login is available only after GitHub OAuth has been configured for the organization.

## Configure site settings

After signing in as an administrator, open:

```text
https://feedback.example.com/acme/settings/site
```

The site settings page contains:

- **Billing** — view the current plan, start checkout when Stripe is configured, or open the Stripe customer portal.
- **Branding** — set an accent color and an optional logo URL.
- **GitHub login** — configure the organization's GitHub OAuth application.

Only administrators belonging to that organization can access site settings.

## Configure GitHub OAuth

GitHub OAuth is configured per organization. Follow the [GitHub OAuth setup guide](self-hosting/github-oauth.md) for the complete instructions. Create or use a GitHub OAuth App, then set its authorization callback URL to:

```text
https://feedback.example.com/acme/auth/github/callback
```

Replace `acme` with the organization's slug. In Featherboard's **Settings → GitHub** section:

1. Enter the GitHub OAuth App's client ID.
2. Enter the client secret.
3. Select **Save**.
4. Sign out and verify that **Continue with GitHub** appears on the organization login page.
5. Complete a real login and confirm that the user returns to the correct organization.

The client secret is masked when the settings page is loaded. Leaving the masked value unchanged preserves the stored secret; enter a new value only when rotating or replacing it.

## Configure branding

In **Settings → Branding**:

1. Enter an accent color accepted by the browser, such as `#6c63ff`.
2. Enter an HTTPS URL for an optional logo.
3. Select **Save**.
4. Refresh the public board and confirm the accent color and logo are displayed.

Leave a field empty and save to remove that branding value and return to the default appearance.

## First administrator checklist

Before sharing the board, verify:

- The public URL uses HTTPS and matches `PUBLIC_URL`.
- The first administrator can sign in using both the email link and pasted code.
- Expired or reused codes are rejected.
- GitHub OAuth is either configured and tested or intentionally left disabled.
- Branding appears correctly on the public board and login page.
- The SQLite data directory is persistent and included in the backup plan.
- SMTP credentials and Stripe secrets are stored outside source control.
