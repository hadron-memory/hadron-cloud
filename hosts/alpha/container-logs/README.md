# Container log limits on alpha

Docker's default `json-file` log driver has no size limit, and on 2026-11-07 alpha had no `/etc/docker/daemon.json`. Before this change, every container's log except `hadron-server`'s (capped since 2026-10-28) could grow until the disk filled. An 18 GB `hadrontool-slack` log was one cause of the 2026-09-29 disk-full outage (#13, `hrn:node:hadronmemory.com:dev:ops:alpha:docker-log-rotation-gap`).

> **hadron-server since 2026-11-10.** Since 2026-11-10 `hadron-server` uses the `journald` log driver, not `json-file`: its `max-size`/`max-file` options were replaced, because Docker refuses them under `journald`, and its retention is the host journal's. See [hadron-server-journald.md](hadron-server-journald.md) (hadron-cloud#16). Everything else in this file is a record of a one-time inspection and change on 2026-11-07, not a check of the host today; the statements about `hadron-server` carrying these options are historical.

> **Before you run anything on alpha.** The 2026-11-07 work ran under the register row "hadron-cloud#13: bound alpha's Docker container logs", which was one-time and is used and closed. It authorizes nobody to repeat it. Any read or change on alpha described here, including the check at the end, needs an applicable **current** row in the authorization register first.

## The limit (json-file deployments)

On 2026-11-07, each deployment capped then got these Docker run arguments in its `extra_args`, after any arguments it already had. Not every `json-file` container was capped: see the exceptions under "State on 2026-11-07".

```
--log-opt max-size=50m --log-opt max-file=5
```

That is at most 250 MB of logs per container (five 50 MB files, rotated by Docker). On 2026-11-07 `hadron-server` had carried this since 2026-10-28 (the hadron-internal#4 deploy; replaced by journald on 2026-11-10, see above). The others got it on 2026-11-07.

Why per deployment and not a `daemon.json` default:
- A daemon default needs a dockerd restart, which stops every container at once unless live-restore is on.
- It applies only to containers created afterwards.
- Komodo recreates a container on each deploy with whatever `extra_args` holds, so per-deployment arguments survive auto-deploys. `hadron-server` kept its cap through every deploy between 2026-10-28 and 2026-11-07.

**New `json-file` deployments:** add the two `--log-opt` pairs to `extra_args` when you create the deployment. Do not add them to a deployment that uses `--log-driver journald`; Docker refuses them and the container will not start.

## State on 2026-11-07

Capped and recreated once, on the same image (the configured build version is the running one):
`hadron-server` (earlier; journald since 2026-11-10), `hadron-portal`, `hadron-cms`, `hadrontool-gmail`, `hadrontool-google-cal`, `hadrontool-google-drive`, `hadrontool-home-assistant`, `hadrontool-mcp`, `hadrontool-pdf`, `hadrontool-resend`, `hadrontool-scan`, `hadrontool-telegram`, `hadrontool-twilio`, `hadrontool-webfetch`.

Capped in config only, not deployed: `hadrontool-slack`. It has been stopped since 2026-09-29, and a deploy would start it. It takes the cap whenever it is next deployed.

Left uncapped on 2026-11-07, eight containers. Each needs its own decision, and their state since then has not been verified:

| Container | Why it was left |
| --- | --- |
| `hadrontool-ms-exchange` | Runs 0.0.1, but its configured build resolves to 0.0.3. A deploy would upgrade the image. |
| `clamav` | Uses the moving tag `clamav/clamav:1.4`, and the registry digest differs from the running image, so a deploy would pull a new image. |
| `kcu`, `mrserver`, `tapco` | Market Railz apps, not Hadron's. `mrserver`'s log was 487 MB on 2026-11-07. |
| `komodo-core-1`, `komodo-periphery-1`, `komodo-traefik-1` | Komodo's own compose stack, not a Komodo deployment. Recreating Traefik interrupts every public route. |

## Check

This is a production read: run it only under a current register grant (see the note at the top). It is how the 2026-11-07 state was read.

```bash
ssh root@alpha 'for c in $(docker ps --format "{{.Names}}"); do echo "$c $(docker inspect -f "{{json .HostConfig.LogConfig}}" $c)"; done'
```

This prints each running container's driver (`Type`) and options (`Config`). For `json-file`, `"Config":{}` means no limit; `max-size`/`max-file` mean the cap above. For `journald` (`hadron-server`), the options carry no size: retention is the host journal's (`journalctl --disk-usage`; see [hadron-server-journald.md](hadron-server-journald.md)). Other drivers have their own defaults (the `local` driver rotates with no options), so read the driver before the options. The loop covers running containers only; a stopped deployment such as `hadrontool-slack` is checked in its Komodo `extra_args`.
