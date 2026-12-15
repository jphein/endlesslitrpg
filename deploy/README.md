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

Run every `systemctl --user` step as jp, in jp's own session. Use absolute paths throughout: `$P` is the checkout
(`/home/jp/Projects/endlesslitrpg`) and `$B` is a new, dated backup directory. Each phase below starts only when the one
before it succeeded. On a failure, undo **only the phases that completed**, in reverse order, using that phase's undo.

**A. Record (changes nothing; undo: none).**
- Both managers' state for both units: `systemctl --user show` and `systemctl show`, each with
  `-p LoadState,UnitFileState,ActiveState,SubState,MainPID,FragmentPath,DropInPaths,Environment,EnvironmentFiles`.
  Enabled, masked and active are separate facts, and all three are kept.
- `systemctl --user cat` for both units.
- Copies of the fragments, every drop-in, and every environment file they name.
- **Refuse to go on** if any `/etc/systemd/system/litrpg-*` already exists, or if the system manager knows either unit.
  This procedure covers a host where only user units exist.
- `systemctl --user show-environment`, names only. Look for anything the units would inherit from the user manager
  (`LITRPG_*`, `RUST_*`, `LD_*`, `XDG_*`). A system unit does not get these.

**B. Account for every difference (changes nothing; undo: none).**
- `cmp` each fragment with `deploy/`.
- Read each drop-in, each environment line, and each inherited name from A.
- Every difference becomes a system drop-in, goes back into the repo, or is written down in `$B` as dropped on purpose.

**C. Preflight (changes nothing; undo: none).**
- Stage the units and the drop-ins from B in a directory, and run `systemd-analyze verify` on them. In the verify
  output, confirm the drop-ins were loaded.
- `id jp`.
- As jp: both binaries are executable, and `ldd` with the units' `LD_LIBRARY_PATH` reports no `not found`.
- Every `ReadWritePaths=` and `ReadOnlyPaths=` directory exists, since a missing one stops the namespace from being set
  up.

**D. Stop the user units.**
1. `systemctl --user disable --now litrpg-daemon litrpg-engine`.
2. Confirm both units are `inactive`, and that `pgrep -x` finds no `litrpg-daemon` or `litrpg-engine`.
3. With both writers stopped, copy all of `data/`: `cp -a $P/data $B/data`.
4. Check the copy: `cmp` each file, and run `sqlite3 $B/data/story.db 'PRAGMA integrity_check'`, which must say `ok`.

Undo: re-enable and start the states recorded in A.

**E. Move the user fragments and drop-ins into `$B`, then run `systemctl --user daemon-reload`.**

Undo: move them back, run `daemon-reload`, then undo D.

**F. Install the system units.**
1. `sudo install -m 0644 $P/deploy/litrpg-*.service /etc/systemd/system/`.
2. Add the drop-ins from B.
3. `sudo systemctl daemon-reload`.
4. Enable and start exactly the states recorded in A, and nothing more.

Undo: `sudo systemctl disable --now` both units, remove exactly the files installed here, run `daemon-reload`, then undo
E.

**G. Read it back.** A unit whose recorded state is inactive is started only for this check, then returned to that
state.
- `curl --fail --show-error http://localhost:8093/api/version`. The version must match the binary.
- One RSS enclosure or `pcm_url` carries this host's address.
- The user units are inactive, and `journalctl -u` is clean for both.
- **The namespace itself, per running unit.** Run as jp, inside that unit's mount namespace
  (`sudo nsenter -t <MainPID> -m setpriv --reuid=jp --regid=jp --init-groups touch …`), and remove the probe files
  afterwards:
  - daemon: a write in `data/` succeeds; writes in `media/` and in `$HOME` fail;
  - engine: writes in `data/` and `media/` succeed; a write in `$HOME` fails.
- If the engine runs here, let it run one cycle.
- CHECK user-unit-sandbox no longer lists this host's units.

If any check fails, undo F, E and D in that order. Restore `data/` from `$B/data` only if the database itself was
damaged, and with both units stopped.
