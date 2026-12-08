# Docker procedure

Run commands against the engine identified for each side. In the examples, `src` and `dst` are already verified Docker context names and `source_id` is the matched source container ID. Both contexts may be the same. An authorized shell on the Docker host works too.

## Inspect before creating

```bash
docker --context "$src" ps -a --format '{{.ID}}  {{.Names}}  {{.Ports}}  {{.Status}}'
docker --context "$src" inspect --format '{{.Image}} {{.State.Status}} {{json .NetworkSettings.Ports}}' "$source_id"
docker --context "$src" inspect --format '{{range .Mounts}}{{println .Type .Source .Destination .RW}}{{end}}' "$source_id"
docker --context "$src" diff "$source_id"
```

Inspect the deployment definition or selected Docker configuration fields for the entrypoint, arguments, user, environment, networking, restart policy, resource limits and security options. Environment values, command arguments and labels can contain credentials. Read them privately and carry over only what the selected scope requires. Check the writable layer for installed packages, assets or application changes the image alone would miss. Reuse the matching build or reproduce those changes without packaging user data. Docker image snapshots omit volumes and can retain secrets from the writable layer.

On another engine, verify the destination platform and image. Use the same immutable image digest when available, or transfer the verified image with `docker image save` and `docker image load` over the authorized connection. Check space for the image and selected data. Use a protected channel for private data and owner-only permissions for staged secrets.

## Prepare independent storage

- Inspect destination containers (including stopped ones), listeners, volumes and bind paths before choosing a name or port. For Agent Zero, publish the inspected Web UI port to a free loopback port by default. On a VPS, use the requested proxy or an SSH forward. For example, `ssh -L "${local_port}:127.0.0.1:${clone_port}" "$ssh_host"` makes the clone reachable at the local port.
- Map every writable data mount to its own destination. Resolve host paths, symlinks and volume names so a second spelling cannot point back into source data. Review environment-provided database URLs, remote storage and Compose network aliases for the same issue. Choose a new location or clarify before overwriting existing files.
- For an ordinary Agent Zero deployment, mount the new data directory or volume at `/a0/usr`. For a requested source worktree, bind the populated checkout containing `run_ui.py` at `/a0` and give it independent `usr/` storage. Check for nested mounts that would hide the checkout or share runtime state. If Git is needed and the checkout has a linked `.git` file, make its referenced metadata resolvable read-only and verify the commit inside the clone. Avoid mounting the original checkout over the worktree.
- Use `docker create` or a separately named Compose project with the reviewed options. Keep the new container stopped until its storage and configuration are ready. For other applications, use their actual paths and backup procedure.

For example, this Bash command creates a stopped Agent Zero clone with a new data directory. Set `image_id` to the verified image on the destination, `data_dir` to an existing absolute directory on that host, and `ui_port` to the inspected container port. Populate the `runtime_flags` array with the reviewed source options. For a worktree, use the mount mapping above.

```bash
docker --context "$dst" create --name "$clone_name" --pull never \
  "${runtime_flags[@]}" --publish "127.0.0.1::${ui_port}" \
  --mount "type=bind,source=${data_dir},target=/a0/usr" "$image_id"
```

Docker assigns a free host port at start. Substitute the requested host port when one was specified. Supply any source command override after the image.

## Populate the selected data

For an approved regular file, stream Docker's tar archive between contexts. Verify the source path and create the target parent directory first. The example preserves the file's name and ownership. Handle mixed-purpose files with the filtering below before writing them into the clone.

```bash
set -o pipefail
docker --context "$src" cp "${source_id}:${selected_file}" - |
  docker --context "$dst" cp -a - "${clone_name}:${target_dir}/"
```

- **Fresh.** Start with empty application data. Check image defaults and container environment overrides for embedded source credentials. Establish the destination's required login protection before publishing it.
- **Settings and model credentials.** Resolve these paths under the installed version's `/a0/usr`. Copy ordinary preferences from `settings.json` and the model configuration from `plugins/_model_config/config.json` and `plugins/_model_config/presets.yaml`. Filter mixed-purpose settings such as MCP definitions and variables. Parse `.env` and `secrets.env` privately and allowlist keys for the configured model providers. Include relevant provider-specific OAuth settings and private credential files under `plugins/_oauth/` with owner-only access. Copying a rotating refresh token can leave one instance needing a separate sign-in. Keep unrelated credentials, plugin data, historical backups and integrations out of this mode.
- **All persistent data.** Include each in-scope bind, volume and application-managed store. Use a database-native backup or a consistent filesystem snapshot for live databases. If consistency requires pausing or stopping the source, agree on downtime first. Restore into the clone's own storage, preserving ownership and permissions. When jobs or integrations could act twice, keep them inactive on the clone until parallel operation is intended.

Remove any copied `A0_PERSISTENT_RUNTIME_ID` from the clone's environment and dotenv file before first boot so Agent Zero generates its own. Configure the destination origin for browser access and preserve authentication and CSRF protections.

## Verify before handing over

Start the prepared clone with `docker --context "$dst" start "$clone_name"`. Read the assigned endpoint with `docker --context "$dst" port "$clone_name" "$ui_port/tcp"`. Check Docker health when configured and the application through the intended access path (Agent Zero Web UI and `/api/health`). Inspect mounts on both sides. For a worktree, check a known file or a temporary marker through the bind. Verify the selected model preset and credential presence without revealing values. For a full copy, sample restored records and verify the intended scheduler and integration state. Check that the source is still in its original state.

If creation or transfer fails, keep an incomplete clone stopped. On retry, identify resources created by this attempt before reusing or cleaning them up. Report the specific failed check, keeping the source and pre-existing destination data intact.
