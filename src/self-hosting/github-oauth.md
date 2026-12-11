# GitHub OAuth login

GitHub login is configured separately for each Featherboard organization. An administrator creates a GitHub OAuth App, then saves its Client ID and Client Secret in that organization's **Site settings → GitHub login** section.

## Create the GitHub OAuth App

1. Open [GitHub Developer settings](https://github.com/settings/developers).
2. Select **OAuth Apps**, then **New OAuth App**.
3. Use the public Featherboard URL as the application homepage URL.
4. Copy the exact **Authorization callback URL** shown in Featherboard Site settings into the GitHub application.
5. Copy the GitHub Client ID into Featherboard. Generate a client secret and copy it into Featherboard once; GitHub will not show the full secret again.

The callback URL includes the organization slug:

```text
https://<public-host>/<org-slug>/auth/github/callback
```

For the hosted default organization, the value is:

```text
https://app.featherboard.net/default/auth/github/callback
```

Self-hosted installations and other organization slugs use their own generated URL. Do not guess or reuse another organization's callback URL.

## Keep the secret private

The Client ID is public application metadata. The Client Secret is a credential and must remain private. Store it only in Featherboard Site settings and protect database backups because the SQLite database contains per-organization OAuth configuration.

When an existing secret is displayed as a masked value, leaving it unchanged preserves the stored secret. Clearing the field deliberately removes it.
