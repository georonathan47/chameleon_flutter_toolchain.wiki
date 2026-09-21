# Contributing

## Bootstrapping the monorepo

```bash
git clone https://github.com/georonathan47/chameleon_flutter_toolchain
cd chameleon_flutter_toolchain

fvm flutter --version   # confirm 3.44.0 resolves
dart pub global activate mason_cli
dart pub global activate melos

melos bootstrap
melos run analyze
melos run test
```

`chameleon_ui` and `chameleon_core` are Dart-native pub workspace members
(root `pubspec.yaml`'s `workspace:` list) — `melos bootstrap`/`run` cover
both. **`chameleon_lints` does not join that workspace**: `custom_lint`
pins `cli_util ^0.4.2`, melos itself pins `cli_util >=0.5.0 <0.7.0`, and
those two constraints have zero overlap. It resolves and tests fine
standalone:

```bash
cd packages/chameleon_lints
dart pub get && dart analyze && dart test
```

## Working on a brick or the CLI

Bricks aren't runnable on their own — you need to bundle and either
register them locally or reference the bundle from the CLI:

```bash
mason bundle bricks/chameleon_app -t dart -o cli/chameleon_cli/lib/src/bundles/
mason bundle bricks/chameleon_feature -t dart -o cli/chameleon_cli/lib/src/bundles/
mason bundle bricks/chameleon_bloc -t dart -o cli/chameleon_cli/lib/src/bundles/

dart pub global activate --source path cli/chameleon_cli
```

**Re-bundle after every brick change** — the CLI ships the brick as a
compiled-in bundle, not a live filesystem reference, so an edit to a
`__brick__` file does nothing until you re-run `mason bundle`.

## The generate-and-verify e2e matrix

```bash
bash e2e/run_matrix.sh
```

Generates a real app for each of four flag combinations that matter
(defaults, `cubit`+`auto_route`, `--biometrics`, `--permissions`) via the
real `chameleon` CLI, and gates on `flutter analyze` + `flutter test` +
`dart run custom_lint` for each. A passing variant's scratch directory is
deleted automatically; a failing one is left in place for inspection.
`tool/checks.sh` output is shown but isn't part of the pass/fail gate —
every fresh app fails its own "no leftover TODOs" guardrail by design (a
`TODO(chameleon)` placeholder meant to stay until a real backend contract
exists).

This is also `.github/workflows/ci.yml`'s `e2e` job, on every push/PR.

## Tagging a new package version

`chameleon_ui`/`chameleon_core`/`chameleon_lints` are consumed by generated
apps via pinned `git:` tag refs, not path or version-range dependencies.
Bumping one for consumers:

```bash
git tag chameleon_ui-v0.2.0
git push origin chameleon_ui-v0.2.0
```

then update that ref's default in `bricks/chameleon_app/brick.yaml` *and*
its hardcoded copy in `cli/chameleon_cli/lib/src/commands/create_command.dart`
(kept in sync by hand, deliberately — the bundled generator does raw
mustache substitution with no fallback to a brick.yaml default for a var
it isn't given) — then re-bundle, re-verify, commit, push. Apps already
generated keep whatever ref they were generated with until someone bumps it
by hand in their own `pubspec.yaml`.

## A note on this wiki

This wiki is plain Markdown, edited the same way as the main repo's own
docs — clone `https://github.com/georonathan47/chameleon_flutter_toolchain.wiki.git`
directly, or use GitHub's in-browser editor. `images/` holds the three
flavor icon PNGs used throughout.
