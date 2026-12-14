# RSpec BMW apps

Add `rspecbmw/main` in MGU Store and choose the `main` branch. This source lists apps for BMW iDrive 7. Experimental apps are available from [rspecbmw/testing123](https://github.com/rspecbmw/testing123).

## Cluster Themes 0.36.11

Install **cluster-render** first from `robertnisipeanu/idrive-apps`. Then install **Cluster Themes** from this source. Open the app on the center screen while parked and choose a theme.

Aero, Apex, Circuit, Giallo, Hexa, Notte, Pista, Rosso, Veloce, Vetro and Viaggio are included in one app. Select **Off** to return to the BMW display.

![Viaggio](docs/images/cluster-viaggio.png)

[App guide](apps/cluster_themes/README.md) ? [Original release source](https://github.com/jsbaughman/apps/tree/da7b5796847b4f478338f943cb1dbcef9a474d50)

This is an archived version from 7 December 2026. It uses the original app ID, so check the version before updating an existing installation. This version reads the vehicle VIN for a diagnostic check and displays the masked result in Settings.

## Use at your own risk

This unofficial software draws over the instrument display. The original authors left warning light visibility unverified. Check the display while parked and switch the theme off if anything looks wrong. Follow BMW warnings and never configure the app while driving. Installation may affect your warranty. This distribution has not been tested on a vehicle.

## Credits and licensing

Cluster Themes by [jsbaughman/apps](https://github.com/jsbaughman/apps), copyright 2026 bimmer-lab. See the [MIT license](LICENSE), [third-party notices](apps/cluster_themes/NOTICE) and [MGU App Kit license](kit/LICENSE). The [changelog](CHANGELOG.md) covers the original project.

## Adding apps

Place each compatible app in its own folder under `apps/` with an `app.json` manifest and a unique ID. The catalog discovers apps through the `apps/*` path. Check build compatibility with `kit/tools/build.py` before publishing.

