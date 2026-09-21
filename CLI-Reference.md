# CLI Reference

```
$ chameleon --help
Chameleon project scaffolding.

Usage: chameleon <command> [arguments]

Available commands:
  bloc       Add a bloc/cubit to an existing feature of a Chameleon app.
  create     Create a new Chameleon Flutter application.
  doctor     Check the Chameleon Flutter toolchain.
  feature    Add a clean-architecture feature to an existing Chameleon app.
  firebase   Firebase project checks.
  update     Check for and install a newer chameleon_cli release.
```

Every command supports `-h`/`--help`. This page is a static snapshot —
`chameleon help <command>` is always the source of truth.

## `chameleon create <project_name>`

See **[Creating an App](Creating-an-App)** for the full walkthrough.

```
-h, --help               Print this usage information.
    --org                Reverse-domain organization identifier. (default: com.example)
    --desc               (default: "A Chameleon Flutter application.")
-o, --output-dir         Directory the project is created in. (default: .)
    --state              [bloc (default), cubit]
    --router             Router package. [go_router (default), auto_route]
    --permissions        [camera, microphone, photos, location, notification, contacts]
    --[no-]biometrics    Wire BiometricAuthenticator to local_auth.
    --[no-]install       Run flutter pub get. (default: on)
    --[no-]codegen       Run build_runner. (default: on)
    --[no-]verify        Run flutter analyze + flutter test before reporting success. (default: on)
    --[no-]git           Initialise a git repo and make the first commit. (default: on)
    --[no-]fvm           Force fvm on/off. Defaults to auto-detecting a .fvmrc.
```

## `chameleon feature <feature_name>`

See **[Adding Features & State](Adding-Features-and-State)**. Must be run
from an existing Chameleon app's root.

```
-h, --help            Print this usage information.
    --[no-]codegen    Run build_runner. (default: on)
    --[no-]verify     Run flutter analyze + flutter test before reporting success. (default: on)
    --[no-]fvm        Force fvm on/off. Defaults to auto-detecting a .fvmrc.
```

## `chameleon bloc <bloc_name> --feature <feature_name>`

See **[Adding Features & State](Adding-Features-and-State)**. The target
feature must already exist.

```
-h, --help                   Print this usage information.
    --feature (mandatory)    The existing feature (under lib/features/) to nest this in.
    --[no-]cubit             Generate a Cubit instead of a Bloc.
    --[no-]codegen           Run build_runner. (default: on)
    --[no-]verify            Run flutter analyze + flutter test before reporting success. (default: on)
    --[no-]fvm               Force fvm on/off. Defaults to auto-detecting a .fvmrc.
```

## `chameleon doctor`

No flags. Checks Flutter, Dart, git (all required), `very_good_cli` and
CocoaPods and `firebase-tools` (all warning-only — missing doesn't block
other commands, just reduces what they can do). See
**[Getting Started](Getting-Started)**.

## `chameleon update`

See **[Updating & Firebase](Updating-and-Firebase)**.

```
-h, --help            Print this usage information.
    --repo-url        Git URL of the chameleon_flutter_toolchain repo to check.
                      (default: https://github.com/georonathan47/chameleon_flutter_toolchain)
    --ref-prefix      Tag prefix chameleon_cli releases are tagged with. (default: chameleon_cli-v)
    --[no-]dry-run    Report what would happen without reactivating.
```

## `chameleon firebase verify <project-id> [<project-id> ...]`

See **[Updating & Firebase](Updating-and-Firebase)**. No flags beyond
`--help` — every positional argument is a project ID to check.

## Next

**[Architecture →](Architecture)**
