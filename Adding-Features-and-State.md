# Adding Features & State

Two commands operate on an *existing* Chameleon app (run from that app's own
root — both check for the `.chameleon/template.yaml` marker `chameleon create`
leaves behind, and refuse to run anywhere else).

## `chameleon feature` — a full clean-architecture slice

```bash
chameleon feature beneficiaries
```

Generates `lib/features/beneficiaries/`:

```
data/
  datasources/   isolate-wrapped remote datasource (runApiCall/compute)
  models/        @freezed model, fromJson + part '*.g.dart'
  repositories/  implements the domain repository, returns TaskEither
  services/      the feature's own ChopperClient/api client
di/              @injectable module registering this feature's ChopperClient
domain/
  entities/
  repositories/  abstract repository contract
  usecases/
presentation/
  bloc/          Initial → InProgress → Success/Failure skeleton
  pages/
  widgets/
```

Plus matching tests under `test/features/beneficiaries/`. Then runs the same
`build_runner` → `flutter analyze` → `flutter test` gate `create` does
(skippable with `--no-codegen`/`--no-verify`).

Refuses to run if `lib/features/beneficiaries` already exists — it never
overwrites a feature.

**After it runs**, you still need to: fill in the entity/model's real fields
(the placeholder is a bare `id`/`name`), wire `BeneficiariesPage` into your
router, and — if the endpoint needs no-auth or idempotency handling — see
the `TODO` in `core_module.dart`.

## `chameleon bloc` — a second piece of state management

Not every UI state belongs in the feature's main bloc. A filter panel, a
multi-step form, a toggle — these often deserve their own bloc/cubit,
*not* wired to a repository (that's what `chameleon feature` already did).

```bash
chameleon bloc filters --feature beneficiaries
chameleon bloc search --feature beneficiaries --cubit
```

Generates `lib/features/beneficiaries/presentation/bloc/filters_bloc.dart`
(or `filters_cubit.dart` with `--cubit`) plus sealed states and a
`bloc_test`-based test — a generic `Initial → InProgress → Success/Failure`
skeleton, same shape as the one `chameleon feature` generates, just not
pre-wired to any repository call.

Requires `--feature <name>` to already exist (`chameleon feature` first).
Refuses to run if that bloc/cubit file already exists.

## Why two commands instead of one

`chameleon feature` assumes "new feature = new repository call = new Bloc" —
a reasonable default, but not the only state a feature ends up needing.
Splitting the two means a feature's *main* data-fetching bloc and a
*secondary* piece of local UI state (which `chameleon_lints`' rules still
apply to identically — see [Architecture](Architecture)) aren't forced
through the same generator, which would otherwise need to either always
wire a repository (wrong for local-only state) or never wire one (wrong for
the main case).

## Next

**[CLI Reference →](CLI-Reference)** for every flag on every command, or
**[Architecture →](Architecture)** for how these generated pieces fit
together.
