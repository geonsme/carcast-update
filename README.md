# carcast-update

Public update packages for com.sven.mycar (车机投屏宝). Source code is private.

- `update.json` — update manifest fetched by the app (raw CDN)
- `apk/mycar-latest.apk` — current release APK at a fixed path (overwritten each release so git thin-pack pushes only its binary delta)
- `apk/mycar-<version>-<code>.apk` — versioned archive APKs
