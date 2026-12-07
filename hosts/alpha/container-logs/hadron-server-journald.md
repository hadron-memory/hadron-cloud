# hadron-server logs go to journald (alpha)

**Why.** With Docker's `json-file` driver a container's log is deleted with the container, and Komodo removes the old container on every deploy. On 2026-11-10 the 11:22Z deploy stop (0.0.1874 → 0.0.1875) exited 1 and its logs were already gone (hadron-cloud#15, hadron-server#3845). With `journald` the logs live in the host journal and outlive the container.

**What changed (applied 2026-11-10 23:23Z by Otto, register row "hadron-cloud#15 / hadron-server#3845: keep hadron-server's container logs").** The `hadron-server` Komodo Deployment's `extra_args`, and nothing else:

```
before: --add-host=host.docker.internal:host-gateway --memory=6g --log-opt max-size=50m --log-opt max-file=5
after:  --add-host=host.docker.internal:host-gateway --memory=6g --log-driver journald --log-opt tag=hadron-server
```

The json-file caps had to be **replaced**, not kept: `max-size`/`max-file` are json-file options and Docker refuses them under `journald`, so the next deploy would have failed to start the container.

Config only: no restart was triggered for it. It took effect at the next normal deploy, whose container (the first on journald) booted 2026-11-10 23:44Z. No `daemon.json`, no dockerd restart, no other container. The old value is saved on alpha in `/root/komodo/hadron-server-extra-args-before-journald-20261110.json`.

**Disk bound.** journald, not Docker, bounds it: alpha's journal is persistent (`/var/log/journal`). The journal is shared by every service on the host, so there is no per-service bound, and how long hadron-server's lines stay depends on everything else that logs there. No cap or retention has been measured for this record (the register row records none); read the host's journald settings and `journalctl --disk-usage` under a current grant before relying on a figure.

**Rehearsed** first on the `otto-bg` Incus stack (Komodo 2.3.4, alpha runs 2.3.3; Docker 26 vs alpha's 29, both list the journald plugin): a Deployment with these exact args deployed, redeployed and was destroyed. Both containers' log lines stayed in the journal after removal, while `docker logs` on the removed container failed.

## Before you run anything below

Everything below on alpha is production: reading the journal or `docker` state is a production read, and the rollback is a production change. Each needs an applicable **current** row in the authorization register before you run it. The 2026-11-10 row above was one-time and is used: it covered Otto's change and its first-deploy verification, and it authorizes nobody to repeat them.

## Reading the logs

```bash
ssh root@alpha
journalctl -t hadron-server --since -1h            # all hadron-server containers
journalctl CONTAINER_NAME=hadron-server -o short-iso
docker logs hadron-server                          # still works for the running container
```

One container, also after its removal, by its 12-character ID. journald stores the ID as the field `CONTAINER_ID`; set the variable first, because a literal `<12-char id>` placeholder is a shell redirection and fails (`bash -n` rejects it):

```bash
# 1. Find the former container's ID from the journal: show the last entry in a time window
#    around when it ran (adjust the window), and read its CONTAINER_ID field.
journalctl -t hadron-server --since "2026-11-10 11:00" --until "2026-11-10 11:30" -o verbose -n 1 | grep CONTAINER_ID=
#    Or list every ID that has logged (unordered; match each against a time window as above):
journalctl -t hadron-server -F CONTAINER_ID

# 2. Use it, quoted.
CONTAINER_ID="0123456789ab"        # replace with the 12 characters found above
journalctl -t hadron-server CONTAINER_ID="$CONTAINER_ID" -o short-iso
```

## Rollback

Set `extra_args` back to the "before" line above in Komodo (UI, or `UpdateDeployment` with only `extra_args`). It takes effect at the next deploy, like the change itself.

## How the change was verified (historical)

This is the sequence the 2026-11-10 grant covered, kept as a record. Repeating any step needs a current grant (see above).

The container this change replaced used `json-file`, so its logs were never in journald and removing it deletes them. If those logs are needed, capture them (`docker logs`) **before** the first deploy removes it; checking the journal afterwards cannot show them preserved.

On the first deploy, the check was of the **new** container only: `docker inspect -f '{{json .HostConfig.LogConfig}}' hadron-server` shows `{"Type":"journald","Config":{"tag":"hadron-server"}}`, and `journalctl -t hadron-server` has its boot lines. Preservation of a removed journald-backed container could only be checked on a **later** deploy: after it, the outgoing container's lines are still readable by its `CONTAINER_ID` (see "Reading the logs").

**Verified 2026-11-11 06:28Z (Otto, read only, under the 2026-11-10 row).** First-deploy check: the first journald container booted 2026-11-10 23:44Z, and the running container (0.0.1918) shows the LogConfig above; `docker logs` and `journalctl -t hadron-server` both work. Preservation check: by then 22 journald-backed containers had been removed, and their lines were still readable by `CONTAINER_ID`. Nothing changed during verification. These are facts as of 2026-11-11, not a check of the host today.
