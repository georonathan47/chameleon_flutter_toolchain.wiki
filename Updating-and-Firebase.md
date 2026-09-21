# Updating & Firebase

Two commands that don't fit neatly under "scaffolding" but live in the same
CLI.

## `chameleon update` — keeping the CLI itself current

```bash
chameleon update
chameleon update --dry-run
```

Runs `git ls-remote --tags --refs` against this repo, looks for the highest
semver tag matching `chameleon_cli-v*`, and — if it's newer than the
running CLI's own version — reactivates via:

```bash
dart pub global activate --source git \
  https://github.com/georonathan47/chameleon_flutter_toolchain \
  --git-path cli/chameleon_cli \
  --git-ref chameleon_cli-vX.Y.Z
```

`--dry-run` reports what it *would* do without actually reactivating.
`--repo-url`/`--ref-prefix` let a fork point this at itself instead.

If you see `No tags matching "chameleon_cli-v*" found` — that's not an
error, it just means no CLI version has been tagged yet. Check
`chameleon_ui`/`chameleon_core`/`chameleon_lints`' own tags (e.g.
`--ref-prefix chameleon_ui-v`) if you want to confirm the mechanism itself
is reaching the repo.

## `chameleon firebase verify` — a read-only sanity check

Chameleon has **no Firebase dependency of its own** — see
[Architecture](Architecture#chameleon_core). If you wire Firebase into a
generated app by hand (Crashlytics, Remote Config, whatever you need), this
command lets you confirm a project ID is real and accessible *before* you
start wiring, with zero side effects:

```bash
chameleon firebase verify my-project-id
chameleon firebase verify dev-project stg-project prod-project
```

Under the hood this runs `firebase apps:list --project=<id>` per ID — a
real, targeted API call under whoever is logged in (`firebase login`), but
one that only reads. It lists whatever apps already exist for that project,
or fails if the project doesn't exist or you can't access it. Nothing is
registered or created.

Multiple project IDs are checked independently — one failing doesn't stop
the rest from being checked, and the command reports which ones failed at
the end.

Requires `firebase-tools` (`npm install -g firebase-tools`, then
`firebase login`) — reported by `chameleon doctor`, not auto-installed
(it's an npm package, not a Dart one, and needs `firebase login` regardless
of how it's installed).

## Next

**[Contributing →](Contributing)**
