# Patreon Archiver Bridge v1.0.0 (First Official Release)

Welcome to the first official release of Patreon Archiver Bridge (v1.0.0).

Patreon Archiver Bridge is a lightweight, secure native Windows companion application designed to work alongside the Patreon Archiver Chrome Extension. It enables high-speed direct disk saving, handles external video downloads (YouTube, Vimeo, Patreon Video), and bypasses browser download limitations seamlessly.

## Installation & Download

> [Download PatreonArchiverBridge_setup.exe](https://github.com/r1kp/patreon-archiver-bridge/releases/download/v1.0.0/PatreonArchiverBridge_setup.exe)

1. Download the custom installer above (PatreonArchiverBridge_setup.exe).
2. Run the setup wizard, choose your preferred installation directory, and follow the on-screen instructions.
3. Once installed, the bridge connects automatically whenever the Patreon Archiver Chrome extension is active.

## Windows SmartScreen Notice (Unsigned App)

Because this release is freshly compiled and not signed with an expensive commercial certificate, Windows SmartScreen may display a "Windows protected your PC" prompt on first launch.

To proceed with the installation:
1. Click "More info" inside the SmartScreen popup.
2. Click "Run anyway".
Alternatively, right-click the downloaded file, select Properties, check the "Unblock" box at the bottom, and click OK before launching the installer.

## Features in this Release

* Custom Setup Wizard: Modern installer with custom installation path selection, automatic runtime bundling, and automated system configuration.
* Native WPF Dashboard: Real-time connection status monitoring, active browser messaging state, and media downloader engine statistics.
* Modern Dark & Light Mode: Clean user interface built with modern Windows UI styling supporting both dark and light themes.
* Automated Background Updates: Integrated with Velopack to silently check for and apply updates on next launch without manual intervention.
* Clean Uninstallation: Leaves no leftover files. Removes all registry keys, folders, logs, and shortcuts cleanly.
* Free and Open-Source: 100% free with no paywalls, subscriptions, or telemetry.

## Requirements

* Operating System: Windows 10 or Windows 11 (64-bit).
* Browser: Google Chrome, Brave, Microsoft Edge, Opera, or any Chromium-based browser with the Patreon Archiver extension installed.

## Release Assets Information

* PatreonArchiverBridge_setup.exe: The primary recommended setup wizard.
* PatreonArchiverBridge-win-Portable.zip: Standalone portable archive for users who prefer not to run an installer.
* Other files (.nupkg, releases.win.json, -Setup.exe): Required internally by the Velopack auto-update mechanism.
