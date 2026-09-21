# Creating an App

```bash
chameleon create my_app
```

Run this from wherever you want the project created (a parent directory, not
inside another project). What actually happens, in order:

1. **`very_good create`** (or plain `flutter create` if `very_good_cli` isn't
   installed) scaffolds the base Flutter project — flavors, CI config, l10n.
2. **Flavor app icons are installed** into `android/` and `ios/` — the
   [three flavor illustrations](Flavors-and-Icons), not `very_good_cli`'s
   defaults.
3. **The `chameleon_app` Mason brick is overlaid** — this is where clean
   architecture, the DI container, the network layer, the router, and every
   flag below actually take effect.
4. **Dependencies resolve** (`flutter pub get`) and **code generates**
   (`build_runner` — `freezed`, `injectable`, `chopper`, `envied` all run).
5. **Verification gate**: `flutter analyze` + `flutter test` +
   `dart run custom_lint` (the [`chameleon_lints`](Architecture#chameleon_lints)
   rules). The command doesn't report success until all three are clean —
   this is a real gate, not a suggestion.
6. **git is initialized** and the result committed.

Any step from 4 onward can be skipped with a flag (see below) if you want to
inspect the generated tree before it's built/verified/committed.

## Flags

| Flag | Default | What it does |
| --- | --- | --- |
| `--org <domain>` | `com.example` | Reverse-domain org identifier (`--org` + project name = your bundle ID). |
| `--desc <text>` | `A Chameleon Flutter application.` | One-line app description. |
| `-o, --output-dir <path>` | `.` | Where the project directory is created. |
| `--state bloc\|cubit` | `bloc` | Default state-management shape for app-level code. `chameleon feature` always generates a Bloc regardless of this — see [Adding Features & State](Adding-Features-and-State). |
| `--router go_router\|auto_route` | `go_router` | Which router package the generated app uses. |
| `--permissions <list>` | none | Comma-separated: `camera`, `microphone`, `photos`, `location`, `notification`, `contacts`. Adds `permission_handler`, the right `Info.plist`/`AndroidManifest.xml` entries, and (on macOS, if CocoaPods is installed) runs `pod install` as a fallback — see [Architecture](Architecture#swift-package-manager): iOS resolves `permission_handler` via Swift Package Manager by default, which auto-activates each permission straight from the `Info.plist` entries this flag writes; no Podfile macro is actually required, though one's written too as CocoaPods-fallback redundancy. |
| `--biometrics` | off | Wires `BiometricAuthenticator` to `local_auth` (Face ID / Touch ID / fingerprint). You still need to add `NSFaceIDUsageDescription` and the Android biometric permission by hand — `tool/checks.sh` in the generated app verifies both are present. |
| `--no-install` | install on | Skip `flutter pub get`. |
| `--no-codegen` | codegen on | Skip `build_runner`. |
| `--no-verify` | verify on | Skip the analyze/test/lint gate. |
| `--no-git` | git on | Skip `git init` + the first commit. |
| `--fvm` / `--no-fvm` | auto-detected | Force `fvm flutter`/`fvm dart` on or off. Auto-detected from a `.fvmrc` in the output directory by default. |

## Example

```bash
chameleon create beneficiary_app \
  --org com.mycompany \
  --desc "Manages beneficiary payouts" \
  --state cubit \
  --router auto_route \
  --permissions camera,notification \
  --biometrics
```

## What you get

A `lib/` tree shaped like this, ready for your first `chameleon feature`:

```
lib/
  app/              the App widget + DI container access
  bootstrap.dart     shared entrypoint every main_*.dart calls
  core/
    auth/            local_auth wiring (if --biometrics)
    config/          envied-backed per-flavor API base URLs
    di/              injectable/get_it wiring
    errors/          app-specific Failure subclasses
    network/         this app's response envelope shape
    router/          go_router or auto_route, your choice
  main_development.dart
  main_staging.dart
  main_production.dart
```

Plus `.chameleon/template.yaml` (a provenance marker `chameleon feature`/
`chameleon bloc` check for before touching anything), `tasks/lessons.md` and
`docs/` (project-specific guardrails and architecture notes, generated for
*this* app), and `tool/checks.sh`/`tool/verify.sh`.

## Next

**[Flavors & Icons →](Flavors-and-Icons)** or
**[Adding Features & State →](Adding-Features-and-State)**
