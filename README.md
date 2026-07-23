# Jibu Edge releases

APK distribution channel for the Jibu Edge app. The installed app checks the
latest release here and self-updates.

- Manual download: https://github.com/byoosipos/jibu-edge-releases/releases/latest/download/jibu-edge.apk
- Tags are v<version>+<build> from the app pubspec; the +build number is what devices compare.
- A release whose notes contain [mandatory] cannot be skipped by devices.
- Published by tool/release_edge.ps1 in the (private) app repo.
