# Move from upgrade.sh to Docker Compose or Dockhand

Keep the same project, data directory and identity. Switch deployment tools at
the running version first. Change versions only after the checks below pass.
For each command substitute your own project, release and absolute paths.
Run the script commands from the directory containing your original `upgrade.sh`.

## Before the switch

1. Disable deployment workflows, dispatches, timers and image updates. Wait for
   running jobs to finish. Keep the original bundle, private files and deploy
   state available for recovery. Confirm no interrupted deployment is pending.
2. Record the writer version and commit, project name, mount paths, owner IDs,
   Tailscale node, URLs, queue and sync status. Save a known document URL and
   an active share link privately. Record each Worker's live version, domain
   and bindings. Confirm the writer image is available for this version.
   If the release predates `reader-deploy`, keep the live Workers running and
   defer their transfer until a matching release exists. Check that the
   images support your architecture. Use the release's Compose files or,
   for older writers, a compatible standalone file from a newer release.
3. Pause writes. Wait for sync, check failed writes and back up the cloud
   resources. Stop the old project without removing volumes. In the example
   below, choose an unused, private backup directory outside the data tree.

```sh
instance=/absolute/path/to/instance.env
project=waypoint
data=/absolute/path/to/data
backup=/absolute/path/to/new-backup
umask 077
mkdir "$backup"
./upgrade.sh --instance "$instance" status
./upgrade.sh --instance "$instance" compose stop -t 60
tar -C "$data" -cpf "$backup/writer.tar" .
tar -tf "$backup/writer.tar" >/dev/null
```

Use an account that can read every file. Stop on any error. Include both
databases, journals, queue and blobs together. Back up the configuration,
secret files, overrides and `STATE_DIR` separately. Keep copies encrypted.
For Tailscale, verify the actual volume name first and archive the stopped
node state with a trusted local image containing tar. Use the local tag
that the last successful deployment assigned. Stop if it is missing.

```sh
docker volume inspect "${project}_tailscale-state" >/dev/null &&
docker run --rm --pull=never --user 0 --network none \
  -v "${project}_tailscale-state:/state:ro" \
  "waypoint-writer:${project}-current" tar -C /state -cpf - . > "$backup/node.tar"
tar -tf "$backup/node.tar" >/dev/null
```

Never run two copies of the node or writer. Never remove the volumes.
Once backups are verified, remove the stopped project containers and network
to free the name, leaving its bind mount and volumes in place.

```sh
./upgrade.sh --instance "$instance" compose down
```

## Prepare one file and its variables

Use `docker/compose.yaml` for loopback or `docker/compose.tailscale.yaml` for
`TAILSCALE=on`. Each is complete. Set its top-level name to the existing
`COMPOSE_PROJECT` (default waypoint). Keep the service names unchanged.

| Source | Stack setting |
| --- | --- |
| Running writer version | `WAYPOINT_VERSION` without v. Keep this pin during the switch. |
| `DATA_DIR` | `WAYPOINT_DATA_HOST_DIR`, the same absolute path on the Docker host |
| `WRITER_UID`, `WRITER_GID` | `WAYPOINT_UID`, `WAYPOINT_GID` (defaults 1000 and 1000) |
| `WRITER_HOST_PORT` | `WAYPOINT_HOST_PORT` for loopback (default 7410) |
| `TAILSCALE_HOSTNAME` | `WAYPOINT_TS_HOSTNAME` |
| `TAILSCALE_TAGS` | `WAYPOINT_TS_EXTRA_ARGS`, e.g. --advertise-tags=tag:waypoint |
| `TAILSCALE_ENV_FILE` | `TS_AUTHKEY` only. Existing state normally needs no new login. |
| `WRITER_ENV_FILE` | Copy the writer settings by name, including `WAYPOINT_ENV`, both base URLs, `WAYPOINT_SHARE_TOKEN_KEY`, database URL and write token, bucket and write keys, endpoint, region, limits and rerender settings. Set `WAYPOINT_SYNC` explicitly to on if previously omitted, or off for local-only. |

Keep the private writer URL exactly as used in the browser. The file sets
the internal host, port default and /data mount. Compare all other custom
settings with its environment section. Translate `COMPOSE_OVERRIDE`, custom
IMAGE and nondefault network bindings deliberately before starting. Keep the
writer private. Check `WRITER_HEALTH_URL` yourself. `CONFIG_DIR` and `STATE_DIR`
stay with the script. `RELEASE_REPO` and `VERIFY_ATTESTATIONS` do not configure
Compose. Verify the published images manually using [Verify an image](https://github.com/SeanCassiere/waypoint/blob/main/docs/compose.md#verify-an-image).
Compose has no automatic writer rollback.

## Plain Compose

Save the chosen file as `compose.yaml` in a new private directory. There,
run `(umask 077 && touch .env)` once. Enter the mapped settings as
KEY=value lines. Use Compose quoting for literal values, especially dollar
signs and hashes. Check for shell overrides. Do not print resolved settings.
Leave the reader profile disabled for now.

```sh
docker compose config --services
docker compose up -d --wait
docker compose ps
```

## Dockhand instead

1. **Check for an existing stack.** In the right Docker environment, look for the project
   under Compose stacks and containers.
   - If it's already an editable stack, keep a copy of its definition and variables, turn off
     any Git sync, and edit it in place.
   - If it was only managed by the script, finish the stopped-project cleanup above and refresh
     the list.
   - If the name is still taken, stop and find out what owns it. Don't create a second project
     or delete volumes to get around it.
2. **Create the stack.** Choose **Create stack**, use the exact project name, and paste the one
   file. Its top-level `name:` must match the stack name.
3. **Enter the variables** in the right panel. Mark every credential and key as secret before
   saving.
4. **Check before deploying.** Leave **Deploy immediately** off until the service list is right
   and the data path is the absolute path on the target host.
5. **Deploy**, then check that the containers are healthy. With the Tailscale file, confirm that
   no ports are published.

Dockhand stores secrets encrypted, but Docker administrators can still read container settings.

## Verify the writer

Open the original private URL, including the same Tailscale hostname if used.
Confirm the node identity and access policy. Check `/healthz` and `/status` for
the expected version, queue and sync mode. Open an old document, publish
a test revision and confirm it syncs if enabled. Check the original share link.
If data is missing, stop immediately and inspect the mount and project.

## Transfer one reader at a time

Keep the old automation off. Use the existing Worker name and hostname to
update in place. Check the domain carefully because Wrangler can replace
conflicting DNS records. For each target t in `READER_TARGETS` map these values.

| Source | New setting |
| --- | --- |
| `CLOUDFLARE_ENV_FILE` | `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` |
| `READER_t_WORKER`, `READER_t_DOMAIN` | `READER_WORKER`, `READER_DOMAIN` (hostname only) |
| `READER_t_ANALYTICS_DATASET` | `READER_DATASET` |
| `READER_t_RATELIMIT_NAMESPACE` | `READER_RATELIMIT_NAMESPACE` |
| `READER_t_WORKERS_DEV` | `READER_WORKERS_DEV`, default false |
| `READER_t_SECRETS_FILE` | `TURSO_DATABASE_URL`, `TURSO_READONLY_TOKEN`, `R2_BUCKET`, `R2_READER_ACCESS_KEY_ID`, `R2_READER_SECRET_ACCESS_KEY`, `RAW_CAP_KEY` and `R2_ACCOUNT_ID` or `WAYPOINT_S3_ENDPOINT` with optional `WAYPOINT_S3_REGION`, all by name |

For the writer's own storage, set `COMPOSE_PROFILES=reader` or remove the
reader service's profiles line in Dockhand. For different storage or another
target use a uniquely named stack with just `reader-deploy` under services,
no profile, its own version and the settings above. Never overwrite the
writer's database or bucket settings with another target's. Keep each target’s own
share and raw keys. Redeploy in Dockhand or run `docker compose up -d --wait`.
Wait for healthy, check the domain's `/healthz` and `/healthz/deep`, compare
`X-Waypoint-Version` and `X-Waypoint-Sha` and exercise a known link before moving
to the next target. The deployer waits for the matching writer's migrations.

## Follow latest

After every check passes, set `WAYPOINT_VERSION` to `latest` on each stack, then pull and
redeploy.

**With Compose**, run `docker compose pull`, then `docker compose up -d --wait`.

**With Dockhand:**

1. Add `labels: ["dockhand.update=false"]` under `ts-waypoint:`, so the Tailscale container
   stays on its pinned image.
2. Set up a scheduled update check under **Settings → Environments → Edit → Updates**.
3. Enable **Automatically update containers**. It replaces a container when its tag points to a
   new image. The policy covers the whole environment, so exclude any other service you don't
   want updated.
4. Watch the first scheduled run, then repeat the checks above.

To pin a version again, turn updates off and redeploy with that release number.

The [Dockhand manual](https://dockhand.pro/manual/) describes stacks, secret variables and update
schedules. These Dockhand steps haven't been tested on a live installation yet. Check how yours
handles Compose profiles, an existing stack, and the first scheduled update.

## Switch back

Disable image updates and pause writes. Save current settings and take another
stopped backup. Stop every reader deployer first, including separate stacks.
Bring down the new projects without deleting volumes (`docker compose down`
in each directory, with the reader profile still enabled where used).
In Dockhand stop and remove the replacement containers while retaining volumes
and disable redeployment. Confirm no writer or deployer remains running.
Keep the current data directory and node state. Restore the original script
configuration and state paths, carrying over any deliberate credential changes.
Use the original bundle with the current release if possible. Check rollback
compatibility before choosing an older version. Set version below to the numeric release
shown in the writer’s current **Status**, even if the stack tracks latest.

```sh
instance=/absolute/path/to/instance.env
version=X.Y.Z
./upgrade.sh --instance "$instance" --force "$version"
./upgrade.sh --instance "$instance" status
```

Force makes the script redeploy readers even if their saved fingerprints match.
Repeat the writer and reader checks. Re-enable only the original automation.
Do not overwrite newer data with the pre-switch backup as a routine rollback.
