# Flavors & Icons

Every app Chameleon generates ships three build flavors — development,
staging, production — and signals which one you're looking at the same way,
everywhere: a colored banner in the running app, **and** a matching launcher
icon. No guessing which build is on your device from the bundle ID alone.

<table>
<tr>
<td align="center" width="33%">

<img src="images/icon-dev.png" width="180" alt="Development icon" /><br/>
<b>development</b><br/>
red ribbon, red banner

</td>
<td align="center" width="33%">

<img src="images/icon-stg.png" width="180" alt="Staging icon" /><br/>
<b>staging</b><br/>
gold ribbon, gold banner

</td>
<td align="center" width="33%">

<img src="images/icon-prod.png" width="180" alt="Production icon" /><br/>
<b>production</b><br/>
no ribbon, no banner

</td>
</tr>
</table>

## In the running app

`lib/app/view/app.dart` wraps every screen in a `FlavorBanner` from
`chameleon_ui`:

```dart
FlavorBanner(
  shown: FlavorConfig.instance.isNotProd,
  label: FlavorConfig.instance.name,
  color: Color(FlavorConfig.instance.bannerColor),
  location: FlavorConfig.instance.isDev
      ? BannerLocation.bottomStart
      : BannerLocation.bottomEnd,
  child: child ?? const SizedBox.shrink(),
)
```

`FlavorBanner` itself doesn't know what a "flavor" is — it just takes a
color, a label, and a boolean. Each flavor's actual color is set once, in
that flavor's own entrypoint:

| File | Flavor | `bannerColor` |
| --- | --- | --- |
| `lib/main_development.dart` | dev | `0xFFD32F2F` — red |
| `lib/main_staging.dart` | stg | `0xFFEFBF04` — gold, sampled directly from the staging icon's ribbon |
| `lib/main_production.dart` | prod | `0x00000000` — fully transparent, i.e. the banner never shows |

```dart
// lib/main_staging.dart
void main() {
  FlavorConfig.initialize(
    flavor: Flavor.stg,
    name: 'STG',
    bannerColor: 0xFFEFBF04,
  );
  unawaited(bootstrap(() => const App()));
}
```

## On the home screen

The three illustrations above are baked directly into `chameleon_cli`
(`cli/chameleon_cli/lib/src/icons/flavor_icon_sources.dart`, embedded as
base64 so a generated app needs no network fetch and the CLI needs no
runtime asset resolution). `chameleon create` installs the right one into
every launcher-icon slot both platforms need:

- **Android**: legacy mipmap densities (mdpi → xxxhdpi), the adaptive-icon
  foreground layer, and the Play Store listing icon — for all three flavor
  product flavors.
- **iOS**: an Xcode 26 Icon Composer `.icon` bundle per flavor
  (`AppIcon-dev.icon`, `AppIcon-stg.icon`, `AppIcon.icon`), upscaled from the
  512×512 source to 1024×1024 since Icon Composer expects a higher-res
  layer than Android ever needs.

You don't do anything to get this — it happens automatically as part of
`chameleon create`, before the brick is even overlaid.

## The in-app loading indicator is a different thing entirely

`chameleon_ui`'s `ChameleonMark`/`ChameleonSpinner` (used for loading
states) is a separate, fully procedural `CustomPainter` — a flat chameleon
silhouette drawn in Dart `Canvas` code, no image asset at all. It's
unaffected by the launcher-icon artwork above; if you want to swap out the
default app icon for your own brand, you only need to replace the base64
constants in `flavor_icon_sources.dart` (or fork the CLI) — the loading mark
stays as-is.

## Why gold, not blue, for staging

Early on, staging's banner color was an arbitrary blue with no artwork to
match. Once real launcher-icon artwork existed with a gold "STG" ribbon, the
banner color was updated to the *exact* pixel value sampled from that
artwork (`rgb(239,191,4)` → `0xFFEFBF04`) rather than picking two
independent "close enough" colors — the banner and the icon ribbon are
identically colored by design, not by coincidence.

## Next

**[CLI Reference →](CLI-Reference)** or back to **[Home](Home)**
