# Architecture

```
packages/
  chameleon_ui/      design tokens, theme, shared components
  chameleon_core/    failures, logging, network layer, feature flags, DI
  chameleon_lints/   custom_lint rules enforced in every generated app
bricks/
  chameleon_app/     Mason brick — the app skeleton
  chameleon_feature/ Mason brick — a feature slice
  chameleon_bloc/    Mason brick — a bloc/cubit slice
cli/
  chameleon_cli/     the `chameleon` executable
```

## `chameleon_ui`

Tokens (`ChameleonColors`/`ChameleonSemanticColors`, `ChameleonSpacing`,
`ChameleonTypography` — one fixed type ramp, no per-flavor font-swap
gimmicks), a single `ChameleonTheme.light` built from those tokens, and
shared components: `FlavorBanner` (see
**[Flavors & Icons](Flavors-and-Icons)**), toast messaging
(`ChameleonToastMessenger` — every generated app bans `SnackBar`/
`ScaffoldMessenger` outright, enforced by `chameleon_lints`), a glass-surface
effect, and the procedural `ChameleonMark`/`ChameleonSpinner` loading
indicator.

**Design rule this package holds itself to**: a design-system package must
not know what a "flavor" is. `FlavorBanner` takes a plain `color`/`label`/
`shown` — the *app* decides what those mean, not the package.

## `chameleon_core`

Vendor-agnostic cross-cutting infrastructure:

- **Errors**: an unprefixed `Failure` hierarchy (`NetworkFailure`,
  `ServerFailure`, `UnauthorizedFailure`, ...) apps extend for their own
  domain failures.
- **Network**: a `chopper`-based client factory, an `AuthInterceptor`, and a
  safe-by-default `RetryInterceptor` that only retries `GET` requests or
  ones carrying an `Idempotency-Key` — never a bare `POST`/`PATCH`/`DELETE`,
  to avoid duplicate side effects on retry.
- **Logging**: `ChameleonLogger`, console-gated on `kDebugMode` and non-prod
  flavor, with pluggable crash-reporter/analytics-reporter seams.
- **Feature flags**: a `FeatureFlags` interface with a `NoopFeatureFlags`
  default.
- **Auth**: `BiometricAuthenticator` with a `NoopBiometricAuthenticator`
  default, wired to `local_auth` only if a generated app passes
  `--biometrics`.

**Every one of those vendor integration points ships a safe no-op default.**
Nothing in `chameleon_core` — or in any generated app — requires Firebase or
any other vendor by default. Wiring a real crash reporter, analytics
provider, or feature-flag backend is an opt-in step you take in your own
app, not something this toolchain assumes for you.

## `chameleon_lints`

Three `custom_lint` rules, each turning a real bug found once into
enforced static analysis:

| Rule | Catches |
| --- | --- |
| `chameleon_no_set_state` | Any bare `setState(...)` call — widget-local state belongs in a Cubit/Bloc, no exceptions. |
| `chameleon_bloc_provider_value_for_di` | `BlocProvider(create: (_) => getIt<X>())` where `X` is a DI-registered singleton — should be `BlocProvider.value(...)` instead, or the DI container ends up holding a closed bloc. |
| `chameleon_no_function_type_in_injectable_ctor` | A function-typed constructor parameter on an `@injectable`/`@lazySingleton` class's unnamed constructor — `injectable` can't resolve it and fails at DI-container build time. |

Wired into every generated app automatically: `dart run custom_lint` is part
of the same gate `flutter analyze`/`flutter test` are, in `chameleon create`,
`chameleon feature`, and `chameleon bloc` alike.

## The three Mason bricks

- **`chameleon_app`** — the full app skeleton: DI container, router
  (`go_router` or `auto_route`, your choice — see below), network envelope
  shape, flavor entrypoints, and every flag from
  **[Creating an App](Creating-an-App)**.
- **`chameleon_feature`** — one clean-architecture slice, overlaid into an
  existing app.
- **`chameleon_bloc`** — one bloc/cubit, nested into an existing feature.

All three are bundled into the CLI itself (`mason bundle ... -o
cli/chameleon_cli/lib/src/bundles/`) — a generated app needs no local Mason
registration and no network fetch of the brick at generation time, only
`chameleon_ui`/`chameleon_core`/`chameleon_lints` themselves, resolved via
pinned `git:` tag refs against this same repo.

### Router choice: `go_router` vs `auto_route`

Both are real, fully-generated, fully-tested code paths (`--router
go_router` or `--router auto_route` on `chameleon create`) — not one
implemented and one stubbed. The pieces that don't change either way:
`AppRoutes` (a plain path-constant holder) and `route_guard.dart` (a pure,
framework-agnostic `authRedirect` function + tri-state `AuthState` — deliberately
has zero router-package imports, so it doesn't care which one you picked).
Only `core/router/app_router.dart` and one line of `app/view/app.dart`
differ between the two.

## `chameleon_cli`

The `chameleon` executable — see **[CLI Reference](CLI-Reference)** for
every command. Notably: the flavor icon-generation subsystem
(`lib/src/icons/`) bakes the three
**[flavor illustrations](Flavors-and-Icons)** into the CLI as base64, and
installs the right platform-specific asset set (Android legacy/adaptive/Play
Store icons, iOS Icon Composer bundles) per flavor automatically.

## Swift Package Manager

Every generated app resolves its iOS/macOS native dependencies via **Swift
Package Manager** — Flutter's default dependency manager as of 3.44 (this
toolchain's pinned version, see `.fvmrc`). Nothing in `chameleon create`
turns this on; it's automatic. `ios/Podfile` still exists and CocoaPods
still runs — Flutter falls back to it automatically for any plugin that
hasn't adopted SPM yet — but for a plugin that has, SPM is what actually
resolves it.

This directly matters for `--permissions`: `permission_handler`'s SPM
package finds the generated app's `Info.plist` on its own and enables each
permission whose `NS*UsageDescription` key is present — no Podfile macro
required. `chameleon create --permissions ...` writes both the `Info.plist`
entries (the real, load-bearing mechanism under SPM) *and* the Podfile
macros (redundant, kept only as the CocoaPods-fallback safety net) —
verified for real: a generated `--permissions camera,notification,location`
app's `ios/Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage`
lists `permission_handler_apple` among its resolved packages, and the
matching `Info.plist`/`AndroidManifest.xml` entries are genuinely present,
not just assumed.

If you ever need pure CocoaPods (a legacy CI image, say), that's a Flutter
setting, not anything this toolchain generates:

```yaml
flutter:
  config:
    enable-swift-package-manager: false
```

## Next

**[Updating & Firebase →](Updating-and-Firebase)** or
**[Contributing →](Contributing)**
