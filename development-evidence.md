# Development evidence

[Project overview and demo](README.md)

## From the first store release to 1.2.1

| Milestone | What shipped or was verified |
| --- | --- |
| November 2026 · TV app 1.2.0 | Grok Bot helped troubleshoot fullscreen playback and installation on the studio's 4K TV. The store release supported scheduled media, local caching, and playback during a network interruption. The November handoff records the TV app at 1.2.0 and the scheduling backend at 1.2.2. |
| December 8, 2026 · TV app 1.2.1 | I reported an offline warning that sometimes stayed on screen after recovery. Grok Bot reviewed the sync behavior and delegated the Android fix to a Grok Build cloud agent. The agent reproduced the issue, implemented the patch, tested it in the emulator, and rebuilt the APK. Grok Bot then installed it on the lobby TV and confirmed that the player started. |

## Original Grok Build record

The two cropped panels below show the original pull request description and its Kotlin diff. The description records that **1.2.0 still showed the warning 75 seconds after connectivity returned and two syncs had succeeded**. A local network address was redacted.

![Cropped Grok Build pull request description and Kotlin diff for the offline warning fix](./grok-build-offline-warning-evidence.png)

### Selected lines from `MainActivity.kt`

The patch gives the warning a separate handler so slide changes cannot cancel its hide timer.

```kotlin
private val statusUi = Handler(Looper.getMainLooper())
private val statusTimeout = Runnable { statusView.visibility = View.GONE }
```

When a fresh playlist arrives, the sync path dismisses the offline warning.

```kotlin
if (!fromCache) {
    offlineAnnounced = false
    if (statusView.text.toString() == getString(R.string.offline)) hideStatus()
    // Other sync handling omitted.
}
```

### Verification

| Check | Result recorded during development |
| --- | --- |
| Android 34 emulator · 1.2.0 | Warning persisted after connectivity returned and live sync succeeded. |
| Android 34 emulator · 1.2.1 | Warning timed out while the slideshow continued offline and was gone after live sync recovered. |
| Local build | Gradle reported `BUILD SUCCESSFUL` and the APK was rebuilt. |
| Store TV · 1.2.1 | Grok Bot recorded a successful in-place install and player launch. The disconnect/reconnect regression was verified on the emulator. |

## APK build fingerprint

I checked the archived store APK against the build record. The file size and SHA-256 matched.

| Field | Value |
| --- | --- |
| Build | Android TV app 1.2.1 · `versionCode 4` |
| File size | 8,424,940 bytes |
| SHA-256 | `1bc354485cbecf88df34777bf7aedd393d7a4ac7ac159125f946344d83c23b61` |

The fingerprint identifies the internal store build. The public demo shows the running system.
