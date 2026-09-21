# Getting Started

## Prerequisites

`chameleon doctor` checks all of these for you, but here's what it's
checking:

| Tool | Required? | Why |
| --- | --- | --- |
| Flutter & Dart | Required | Everything runs through them. Pin your project's version via `.fvmrc` and the CLI auto-detects `fvm`. |
| git | Required | Clones nothing itself, but every generated app's dependencies resolve via `git:` refs, and `chameleon create` runs `git init` by default. |
| [`very_good_cli`](https://pub.dev/packages/very_good_cli) | Recommended | `chameleon create` uses it for the initial VGV bootstrap (flavors, CI config, l10n) if it's installed, and falls back to plain `flutter create` if not. |
| CocoaPods | macOS only, optional | Needed if you pass `--permissions` and want `pod install` to actually run for you. |
| `firebase-tools` | Optional | Only needed for `chameleon firebase verify` — see [Updating & Firebase](Updating-and-Firebase). |

## Install the CLI

```bash
dart pub global activate --source git \
  https://github.com/georonathan47/chameleon_flutter_toolchain \
  --git-path cli/chameleon_cli

export PATH="$PATH":"$HOME/.pub-cache/bin"
```

Add the `export PATH` line to your shell profile so it survives new
terminals. Confirm it worked:

```bash
chameleon doctor
```

```
Chameleon toolchain
  ✓ Flutter  (Flutter 3.44.0 • channel stable)
  ✓ Dart  (Dart SDK version: 3.12.0 ...)
  ✓ git  (git version ...)
  ✓ very_good_cli  (1.3.0)
  ✓ CocoaPods  (1.16.2)
  ✓ firebase-tools  (...)

Toolchain OK.
```

A `⚠` next to a tool means it's missing but optional — `chameleon create`
still works, just with a reduced feature set (plain `flutter create` instead
of the full VGV bootstrap, no `pod install`, etc.). A `✗` on `Flutter`,
`Dart`, or `git` means `chameleon create` refuses to start.

## Working on the toolchain itself

If you're contributing to Chameleon rather than just using it, clone the
main repo (not the wiki) and see **[Contributing](Contributing)** for the
melos/bootstrap workflow and the local Mason brick registration you need
before `mason make`/`mason bundle` will find the bricks.

## Next

**[Creating an App →](Creating-an-App)**
