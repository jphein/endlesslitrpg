# deploy/

`litrpg-daemon.service` and `litrpg-engine.service` are **system** units that run as `User=jp` and `Group=jp`. Install
them into `/etc/systemd/system/`, never into `~/.config/systemd/user/`.

## Why not user units

Their sandbox (`PrivateTmp`, `ProtectSystem=full`, `ProtectHome=read-only`, `ReadWritePaths=`, `ReadOnlyPaths=`) needs a
mount namespace. realmwatch's CHECK user-unit-sandbox tests this on familiar, katana, serialhub and ubox0. On each host it
starts a transient user unit with `ProtectHome=read-only` and one `ReadWritePaths=` hole, and that unit could still
write under `$HOME`. The same unit started as a system unit with jp's uid was denied. All four hosts run with
`kernel.apparmor_restrict_unprivileged_userns=1` (measured 2026-11-29). So on these hosts, as installed until
2026-12-15, both units' filesystem lines did nothing, and the CHECK listed them as void (realmwatch Flow 971f6aa7).
`NoNewPrivileges` is a prctl flag and binds either way. That finding is scoped to these hosts; another systemd or
another policy may behave differently, so test rather than assume.

## What the sandbox guarantees as a system unit (and what it does not)

- Under `/home`, the daemon can write only `data/`, where `story.db` and its WAL live. `media/` is read-only to it. The
  engine can write `data/` and `media/`.
- `ProtectSystem=full` makes `/usr`, `/boot`, `/efi` and `/etc` read-only. It is **not** a write allowlist: `/var`,
  `/srv`, `/opt` and other paths outside `/home` stay writable wherever jp's ordinary permissions allow.
- `PrivateTmp` gives each unit its own writable `/tmp` and `/var/tmp`.

`ProtectSystem=strict` would make the rest of the filesystem read-only too. That change to the units themselves would
need its own test, and it is not made here.

## Per host: the address the daemon advertises

`LITRPG_BASE_URL` goes into every `pcm_url`, `mp3_url` and RSS enclosure, so it must be the address of the host the
daemon runs on. The unit file carries katana's address (`10.0.6.129`). Any other host overrides it with a drop-in and
leaves the unit file byte-identical to the repo:

```
# /etc/systemd/system/litrpg-daemon.service.d/10-base-url.conf
[Service]
Environment=LITRPG_BASE_URL=http://<this host's LAN address>:8093
```

Read the address from the host (`ip -4 -o addr show <lan nic>`), not from memory. On 2026-12-15 familiar's hand-edited
user unit said `10.0.6.115`, which is an HP printer (`npi0f3906.lan`), not familiar (`10.0.6.107`).

## Converting a host from user units

Run every `systemctl --user` step as jp, in jp's own session. Stop at the first step that fails, and roll back.

**1. Record the current state.** Keep all of it in one dated backup directory:
- `systemctl --user cat` and `systemctl --user show -p FragmentPath,DropInPaths,Environment,EnvironmentFiles,UnitFileState,ActiveState,SubState,MainPID`
  for both units;
- copies of the fragment files, any drop-in directories, and any environment files they name;
- `systemctl cat` for any `/etc/systemd/system/litrpg-*` that already exists, and copies of those files.

Enabled, active and masked are recorded separately, because enabled does not mean running and running does not mean
enabled.

**2. Account for every difference.** Compare the effective user config with the repo:
- each fragment with `cmp`;
- each drop-in and environment line, read one by one.

Every difference becomes a system drop-in, goes back into the repo, or is written down as dropped on purpose.

**3. Preflight, before stopping anything:**
- `systemd-analyze verify` on the system units plus their drop-ins, from a staging directory;
- `id jp`;
- the binaries and `LD_LIBRARY_PATH` libraries exist;
- the `ReadWritePaths=` and `ReadOnlyPaths=` directories exist, since a missing one stops the namespace from being set up.

**4. Stop the old units:**
1. `systemctl --user disable --now litrpg-daemon litrpg-engine`.
2. Confirm both units are `inactive` and that no `litrpg-daemon` or `litrpg-engine` process is left.
3. Back up `data/` (both writers are stopped, so the copy is consistent): `sqlite3 data/story.db ".backup '<backup>/story.db'"`.
4. Move the user fragments and drop-ins into the backup directory, then run `systemctl --user daemon-reload`.

**5. Install the system units:**
- `sudo install -m 0644 deploy/litrpg-*.service /etc/systemd/system/`;
- the drop-ins from step 2;
- `sudo systemctl daemon-reload`.

Then enable and start exactly the states recorded in step 1, and nothing more.

**6. Read it back:**
- `curl --fail --show-error http://localhost:8093/api/version`. The version must match the binary.
- One RSS enclosure or `pcm_url` must carry this host's address.
- The old user units are inactive, and `journalctl -u litrpg-daemon` is clean.
- **Test the namespace itself, not the config.** As jp, inside the running daemon's mount namespace
  (`sudo nsenter -t <MainPID> -m setpriv --reuid=jp --regid=jp --init-groups …`):
  - a write in `data/` succeeds;
  - a write in `media/` fails;
  - a write in `$HOME` fails.

  Remove the probe files afterwards. If the engine is enabled, do the same test on it, and let it run one cycle.
- The CHECK user-unit-sandbox no longer lists this host's units.

**Rollback:**
1. `sudo systemctl disable --now litrpg-daemon litrpg-engine`.
2. Remove the `/etc/systemd/system/litrpg-*` files you installed, restore any you backed up, then run
   `sudo systemctl daemon-reload`.
3. Restore the user fragments and drop-ins from the backup, then run `systemctl --user daemon-reload`.
4. Re-apply the recorded enabled and active states.
5. Restore `story.db` from the `.backup` copy only if the database itself was damaged.
