# Upgrades and releases

Featherboard releases use one version number across the source repository, GitHub Release, and Docker image.

- Git tags and GitHub Releases include the `v` prefix, for example `v0.1.0`.
- Docker image tags omit the prefix, for example `featherboard/featherboard:0.1.3`.
- The canonical Docker Hub image is `featherboard/featherboard`. The old `rafman/featherboard` repository is a legacy compatibility image and will not receive new releases; migrate by changing the image name and pinning the desired release tag.
- Each release is published by GitHub Actions after the matching version tag is pushed.
- Public images include `linux/amd64` and `linux/arm64` variants. Docker selects the correct variant for the host architecture.

## Pin the image version

Pin a specific release in production:

```yaml
services:
  featherboard:
    image: featherboard/featherboard:0.1.3
```

Do not use an unpinned `latest` tag for a production deployment. A pinned tag makes upgrades deliberate and gives you a known version to roll back to.

## Upgrade a Docker deployment

1. Review the release notes for the target version.
2. Back up the SQLite database as described in [Backups and restores](backups.md).
3. Change the image tag in `compose.yaml`, for example from `0.1.0` to `0.2.0`.
4. Pull and start the new image:

   ```bash
   docker compose pull featherboard
   docker compose up -d featherboard
   ```

5. Check the container and startup logs:

   ```bash
   docker compose ps
   docker compose logs -f featherboard
   ```

Featherboard applies pending database migrations during startup. Keep the previous image tag available until you have confirmed that the application starts correctly and the board, authentication, email, and other enabled integrations work as expected.

## Roll back an upgrade

If the new release does not start or behaves unexpectedly, stop the service, restore the database backup if the migration changed the schema, set the image back to the previous version, and start the service again:

```bash
docker compose down
cp ./backups/featherboard-YYYY-MM-DD.db ./data/featherboard.db
# Change compose.yaml back to the previous image tag.
docker compose up -d featherboard
```

Only restore a backup when necessary. A database that has already been migrated may not be compatible with an older application version, so verify the restore procedure before relying on it for production recovery.

## Release artifacts

The [GitHub Releases page](https://github.com/FeatherboardHQ/Featherboard/releases) contains the standalone Linux binary and checksum for each public release. The Docker image is available at [Docker Hub](https://hub.docker.com/r/featherboard/featherboard), using the version tag without the `v` prefix.
