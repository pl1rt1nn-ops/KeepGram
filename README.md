<p align="center">
  <img src="TMessagesProj/src/main/res-appicons/mipmap-xxxhdpi/ic_launcher.webp" width="96" alt="KeepGram">
</p>

<h1 align="center">KeepGram</h1>

<p align="center">
  An <strong>unofficial</strong> Telegram client for Android, based on
  <a href="https://github.com/exteraSquad/exteraGram">exteraGram</a> and the
  <a href="https://github.com/DrKLO/Telegram">official Telegram sources</a>.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-orange.svg" alt="License"></a>
</p>

## What is KeepGram?

KeepGram is an unofficial third-party Telegram client for Android. It is built on
[exteraGram](https://github.com/exteraSquad/exteraGram), which in turn is built on the official
[Telegram for Android](https://github.com/DrKLO/Telegram) sources. KeepGram keeps exteraGram's
feature set — including the built-in Python plugin system — and ships with its own branding, an
iOS-inspired look (rounded corners, palette, the [Inter](https://github.com/rsms/inter) typeface),
and its own signing keys and API credentials.

> **KeepGram is not affiliated with Telegram or with the exteraGram team.** It is a community fork,
> built for personal use. It is not distributed through app stores.

AyuGram is a well-known client from the same lineage — it is a derivative fork of exteraGram. KeepGram
is not affiliated with AyuGram either; the common ancestor simply means the two projects share the
same code base.

## Plugins

KeepGram's `full` flavor ships exteraGram's Python plugin system. Plugins are single `.plugin` files
containing Python code; they can hook into the app, expose their own settings, and are managed on the
Plugins screen inside the app.

To try one, grab the bundled demo plugin
[`plugins-pysdk/examples/partial_hooks_demo.plugin`](plugins-pysdk/examples/partial_hooks_demo.plugin),
install it from the Plugins screen (or open the file with the app), and it will appear in the plugin
list. The plugin SDK itself is documented in [`plugins-pysdk/README.md`](plugins-pysdk/README.md).

## Building

### Requirements

Versions are read from `TMessagesProj/build.gradle` and `gradle.properties` — those files are the
source of truth, not this README and **not the `Dockerfile`**.

> ⚠️ **The `Dockerfile` is outdated.** It installs NDK 27.2 and CMake 3.22, but the build actually
> requires NDK 29 and CMake 4.0+ (see `TMessagesProj/build.gradle`). Setting up a build environment
> from the Dockerfile will fail. Install the toolchain versions below instead.

- **JDK 17** — Android Studio with Android Gradle Plugin 9.1 support, or just JDK 17 and the command line
- **Android SDK 37** (compileSdk 37, targetSdk 36, minSdk 24), build-tools 36.0.0
- **NDK 29.0.14206865**
- **CMake 4.0.0+**
- **Python 3.11** for the `full` flavor — on `PATH` as `python3.11`, or set as `python.build` in
  `local.properties`. Exactly 3.11 is required: the compiled plugin SDK (`.pyc` files) is bound to
  the interpreter minor version.
- Gradle 9.4.1 via the bundled wrapper (`./gradlew`); AGP 9.1.1, Kotlin 2.3.20, Chaquopy 17.0.2

### Steps

1. Clone the repository with its submodules:
   ```bash
   git clone --recursive https://github.com/pl1rt1nn-ops/KeepGram.git
   ```
   If you cloned without `--recursive`:
   ```bash
   git submodule update --init --recursive
   ```
2. Choose the application id by setting `APP_PACKAGE` in `gradle.properties`. This value becomes the
   `applicationId` of every built APK, and it **must match the package name in
   `TMessagesProj/google-services.json`** — a mismatch breaks the build.
3. Create a file named `API_KEYS` in the repository root:
   ```
   APP_ID = 123456
   APP_HASH = "abcdef0123456789abcdef0123456789"
   MAPS_V2_API = your-google-maps-key

   SIGNING_KEY_PASSWORD = key-password
   SIGNING_KEY_ALIAS = key-alias
   SIGNING_KEY_STORE_PASSWORD = keystore-password
   ```
   Get your own `APP_ID` and `APP_HASH` at <https://core.telegram.org/api/obtaining_api_id> and a
   Maps key in the [Google Cloud console](https://console.cloud.google.com/google/maps-apis/credentials).
   Do not ship builds with someone else's keys — Telegram forbids distributing clients built with
   API credentials belonging to a different application. `API_KEYS` is git-ignored; keep it that way.
4. [Generate a signing key](https://developer.android.com/studio/publish/app-signing#generate-key)
   and save the keystore as `TMessagesProj/config/exteraGram.jks` (or change the `storeFile` path in
   `TMessagesProj/build.gradle`). Debug builds are signed with the release key too, so a keystore is
   required even for local debug builds.
5. Build:
   ```bash
   ./gradlew :TMessagesProj:assembleFullArm64Debug
   ```
   The APK appears in `TMessagesProj/build/outputs/apk/`. Other variants follow the same pattern:
   `assembleLiteArm64Release`, `assembleFullAfatRelease`, `assembleFullBetaDebug`. Release builds
   use the same variants with `Release` in place of `Debug`.

A `full` build compiles the plugins SDK from `plugins-pysdk/` and downloads a prebuilt plugin
analyzer from GitHub; the analyzer is cached in `Tools/temp` for offline builds. The `lite` flavor
builds the same client without Python, plugins or method hooking.

## Licenses

KeepGram is released under the
[GNU General Public License v3.0 or later](LICENSE) — the license of both Telegram for Android and
exteraGram. Distributing an APK built from this code implies source availability; this repository
stays public for that reason.

exteraGram's own material additionally carries
[supplementary terms](ADDITIONAL_TERMS.md) under GPL §7. KeepGram complies as follows:

- The About screen inside the app keeps a notice that it is **based on exteraGram**, with a link to
  <https://github.com/exteraSquad/exteraGram>.
- The exteraGram name, logos and icons are used only to truthfully state the origin of the code —
  never as branding of KeepGram.
- Author copyright notices in exteraGram source files are preserved.

The iOS-inspired interface uses the [Inter](https://github.com/rsms/inter) typeface, distributed
under the [SIL Open Font License 1.1](https://github.com/rsms/inter/blob/master/LICENSE.txt); the
license text ships alongside the font files in `TMessagesProj/src/main/assets/fonts/`.

## Acknowledgements

- [Telegram for Android](https://github.com/DrKLO/Telegram) — the upstream client
- [exteraGram](https://github.com/exteraSquad/exteraGram) — the immediate base of this fork
- [AyuGram](https://github.com/AyuGram/AyuGram4A) — a derivative fork of exteraGram from the same lineage
- [Inter](https://github.com/rsms/inter) — the Inter typeface

## License

[GNU General Public License v3.0 or later](LICENSE), with [additional terms](ADDITIONAL_TERMS.md)
about attribution and the use of the exteraGram name and logo.
