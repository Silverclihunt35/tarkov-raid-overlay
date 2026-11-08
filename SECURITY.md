# Security policy

## Supported versions
Only the latest release of Tarkov Raid Overlay receives security fixes. The app checks GitHub Releases for updates once a day (you can turn this off in Settings).

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/Silverclihunt35/tarkov-raid-overlay/security/advisories/new).
Include the version, operating system and steps to reproduce.
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
- Anything that makes the app capture the screen without the hotkey, keep screenshots, or send them anywhere.
- Crafted log files or API responses that crash the parser or make it write outside the app's data folder.
- Anything that lets another program or a web page trigger a scan or read the raid history.
- The updater: anything that could install an unsigned or tampered build.

## What Tarkov Raid Overlay does not do
It has no account system, sends no telemetry and uploads nothing. It does not read or write game memory, inject code, hook DirectX, read network traffic or send input to the game. Automatic network requests are the update check and quest and price data from tarkov.dev.
