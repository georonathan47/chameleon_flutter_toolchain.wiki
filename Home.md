<p align="center">
  <img src="images/icon-dev.png" alt="Chameleon dev icon" width="140" />
  <img src="images/icon-stg.png" alt="Chameleon staging icon" width="140" />
  <img src="images/icon-prod.png" alt="Chameleon production icon" width="140" />
</p>

# Chameleon Flutter Toolchain

**Chameleon** is an open-source Flutter app-scaffolding toolchain: a design-system
package, cross-cutting infrastructure, three Mason bricks, and a `chameleon` CLI
that turns `chameleon create my_app` into a production-shaped, clean-architecture
Flutter app in one command — verified with `flutter analyze` + `flutter test` +
`dart run custom_lint` before it ever reports success.

No brand assets to strip out, no license to negotiate — everything here is
free to fork, rename, and make your own.

Repo: **[chameleon_flutter_toolchain](https://github.com/georonathan47/chameleon_flutter_toolchain)**

## The one idea worth knowing before anything else

Every app this toolchain generates signals which build you're running the
same way, everywhere — the debug banner *and* the launcher icon:

| Flavor | Banner / ribbon color | Icon |
| --- | --- | --- |
| **development** | red | ![dev](images/icon-dev.png) |
| **staging** | gold | ![stg](images/icon-stg.png) |
| **production** | transparent — no banner, no ribbon | ![prod](images/icon-prod.png) |

Glance at a phone's home screen or an open app and you know instantly which
build you're looking at. See **[Flavors & Icons](Flavors-and-Icons)** for the
full story, including where those exact colors live in code.

## Where to go next

| Page | What's in it |
| --- | --- |
| **[Getting Started](Getting-Started)** | Install the toolchain, activate the CLI, run `chameleon doctor` |
| **[Creating an App](Creating-an-App)** | `chameleon create` end to end, every flag explained |
| **[Flavors & Icons](Flavors-and-Icons)** | The red/gold/transparent convention, in depth |
| **[Adding Features & State](Adding-Features-and-State)** | `chameleon feature` and `chameleon bloc` |
| **[CLI Reference](CLI-Reference)** | Every command and flag, one page |
| **[Architecture](Architecture)** | What `chameleon_ui`/`chameleon_core`/`chameleon_lints`/the bricks actually do |
| **[Updating & Firebase](Updating-and-Firebase)** | `chameleon update`, `chameleon firebase verify` |
| **[Contributing](Contributing)** | melos, the e2e matrix, CI |

## 30 seconds, if you already know Flutter tooling

```bash
dart pub global activate --source git \
  https://github.com/georonathan47/chameleon_flutter_toolchain \
  --git-path cli/chameleon_cli
export PATH="$PATH":"$HOME/.pub-cache/bin"

chameleon doctor
chameleon create my_app
cd my_app
flutter run --flavor development -t lib/main_development.dart
```

That's a real, generated, clean-architecture app — not a template you fill in
later. `lib/features/` is empty on purpose; that's what `chameleon feature`
is for.
