# Tatkal Pro Browser — Android compatibility project (v1.0)

An independent Android browser shell with the supplied Tatkal Pro 1.1.0 extension bundled as a GeckoView WebExtension. This is **source code, not a compiled APK**. The extension build is marked 1.1.1 locally to distinguish the port. It is not an official IRCTC app and has not been approved by IRCTC or the extension author.

## Build on a computer

1. Extract this ZIP. Open the `TatkalProBrowser` directory (the one with `settings.gradle`) in Android Studio.
2. Install Android SDK Platform 36 and select JDK 17 for Gradle. Use Gradle 8.13. This project does not ship a binary Gradle wrapper. If prompted, select an installed Gradle 8.13 distribution or use `gradle wrapper --gradle-version 8.13` from a terminal with Gradle installed.
3. Allow Gradle to sync and download the GeckoView engine from Mozilla's Maven repository.
4. Choose Build > Build App Bundle(s) / APK(s) > Build APK(s), or run `gradle :app:assembleDebug` in the project directory.
5. The APK should be produced at `app/build/outputs/apk/debug/app-debug.apk`. Install it on your own Android device after reviewing the source. This project targets Android 8.0+.

## Build with GitHub Actions (no Android Studio needed)

1. Create a private repository. Upload all the *contents* of this folder to the root, including the hidden `.github/workflows/build-apk.yml` file. Do not upload only the ZIP.
2. On GitHub, open Actions > Build Android APK > Run workflow (a push also starts it). Enable Actions if your repository has them disabled.
3. If the build passes, open the completed run and download `Tatkal-Pro-Browser-debug` under Artifacts. Extract the artifact ZIP to find `app-debug.apk`.
4. This workflow has been supplied, not executed here. If it fails, review the Gradle log before installing anything.

## Use on Android

- Launch Tatkal Pro Browser. It opens the official IRCTC train-search URL after the extension installation attempt.
- The toolbar includes an address/search field, Back, Forward, Reload, IRCTC home and a tab manager.
- Tap Tatkal Pro when enabled to open the bundled extension's mobile panel. Tap Return to site to close it. The page remains in its own GeckoSession.
- Profiles, countdown, settings and page assistance originate from the supplied package; their on-device behavior is unverified. The extension retains its original IRCTC-only host permissions. No new CAPTCHA/OTP bypass, payment automation, speedup or restriction-evasion features have been added. The original optional automated-click settings remain as provided.

## Port changes and limitations

- Replaced Chrome's service-worker manifest entry with Firefox-compatible background module scripts; changed `chrome` API references to the promise-based `browser` namespace. Kept the supplied minified JS bundles and original icons, CSS and HTML. Removed the Chrome Web Store update URL and store verification metadata, and assigned a local Gecko ID. This is not a signed store extension.
- Converted the Chrome side panel to a native mobile popup. Removed desktop commands from the manifest and disabled the settings link for desktop shortcut configuration. Some legacy sidebar labels and help text remain in the supplied UI.
- Adapted tab creation and activation using GeckoView delegates. Removed desktop window-focus calls and guarded notification event registration. Native Android notification delivery, background scheduling, downloads, external UPI intents, permission prompts, and complex payment flows are not implemented or verified. Website dialogs and mobile layout may require further integration.
- No broad host permissions, custom CA, certificate bypass, Android accessibility automation or injected native JS bridge are included. No APK signing credentials are included. The browser shell does not claim that the original extension is safe: its minified code, vault encryption, and credentials handling have not received a full security audit. Do not enter real account credentials or payment details until reviewed. Use only in compliance with the site's terms; never rely on it for a time-critical booking without testing.
- Local profile storage belongs to the new browser installation and will not automatically migrate from Chrome. Clearing app data removes local data. Android backup is disabled.
- Static validation only: all bundled JS files passed Node syntax checks, manifest assets exist and project XML parses. Android SDK and Gradle are unavailable in the generation environment, so no APK was built, no device test performed, and compatibility with live IRCTC is not established.

## Technical references
- https://mozilla.github.io/geckoview/consumer/docs/geckoview-quick-start
- https://mozilla.github.io/geckoview/consumer/docs/web-extensions
- https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background

Original extension rights remain with its author. Keep this adaptation private unless you have the right to redistribute it.
