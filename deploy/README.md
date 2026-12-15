# deploy/

`litrpg-daemon.service` and `litrpg-engine.service` are **system** units that run as `User=jp`. Install them into
`/etc/systemd/system/`, never `~/.config/systemd/user/`.

## Why not user units

Their sandbox (`PrivateTmp`, `ProtectSystem=full`, `ProtectHome=read-only`, `ReadWritePaths=`, `ReadOnlyPaths=`) needs a
mount namespace. On this fleet `kernel.apparmor_restrict_unprivileged_userns=1`, so a **user** manager cannot build one,
and every one of those lines silently does nothing in a user unit. realmwatch's CHECK user-unit-sandbox measures this per
host. Until 2026-12-15 both units ran as user units on familiar and katana, which made them void units on that CHECK's
list (realmwatch Flow 971f6aa7). `NoNewPrivileges` binds either way.

As system units the sandbox is real. The daemon can write only `data/`, where `story.db` and its WAL live. It reads
`media/` but cannot write it. The engine can write `data/` and `media/`.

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

1. Back up the user unit files, then compare them to the repo with `cmp`. Any difference goes into a drop-in or back
   into the repo; it is not silently dropped.
2. Run `systemctl --user disable --now litrpg-daemon litrpg-engine`, then move the two files out of
   `~/.config/systemd/user/` and run `systemctl --user daemon-reload`.
3. Run `sudo install -m 0644 deploy/litrpg-*.service /etc/systemd/system/`, add the drop-in above if this host is not
   katana, then run `sudo systemctl daemon-reload`.
4. Enable exactly what was enabled before (`sudo systemctl enable --now litrpg-daemon`; the engine only where it was
   enabled).
5. Read it back:
   - `curl -s http://localhost:8093/api/version`;
   - `journalctl -u litrpg-daemon` has no `Read-only file system`;
   - `systemctl show litrpg-daemon -p ProtectHome` gives `read-only`;
   - the CHECK no longer lists the host's units.
