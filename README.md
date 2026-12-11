# Alter Motion In-Store Signage

I built and maintain the digital signage system for the lobby TV at Alter Motion, a sports recovery studio in Shanghai. The team can schedule photos and videos from a web dashboard, and the TV plays the assigned content automatically.

## Demo

![Playlist dates and slide thumbnail in the web dashboard, next to the same slide on the lobby TV.](./dashboard-and-lobby-tv.jpg)

*The scheduling dashboard is on the left. The same slide is playing on the studio’s lobby TV on the right.*

[Watch the 32-second demo](./alter-motion-signage-demo.mp4?raw=true). It follows one playlist from the scheduling dashboard to the lobby TV and shows the screen advancing to the next slide.

[Development evidence](./development-evidence.md) includes the original Grok Build test record, selected Kotlin changes, and the verified fingerprint of the 1.2.1 store APK.

## How it works

The web dashboard uses a FastAPI and SQLite backend to manage media and schedules. I can assign a playlist to the lobby screen, set its dates and times, and let a holiday playlist take priority over the daily rotation. The Android TV player downloads the assigned media and plays it from a local cache if the network connection drops.

In one studio rollout, I published 46 images and two silent videos across the daily rotation and five themed schedules, including two holiday takeovers.

## How I used Grok Bot and Grok Build

I used Grok Bot during development to troubleshoot fullscreen playback and installation on the studio's 4K TV. After launch, I used it to investigate an issue reported at the studio.

### Fixing an offline warning that stayed on screen

On December 8, 2026, I reported that the TV's offline warning sometimes stayed visible after the connection recovered. Grok Bot checked the sync logs and handed the Android fix to a Grok Build cloud agent. On an Android emulator running version 1.2.0, the warning was still visible 75 seconds after the backend came back, even after two successful syncs. The agent found that advancing the slideshow canceled the warning's hide timer.

For version 1.2.1, the agent gave the warning a separate timer and made it disappear as soon as live sync recovered. The agent verified the fix on the emulator. Grok Bot then installed the update on the lobby TV and confirmed the player started.

## How I’ll Keep Using Grok

I plan to keep using Grok Bot and Grok Build to keep Alter Motion’s lobby display running reliably, handle day-to-day maintenance, and build new features. I also want Grok Bot to take on more of the work behind what plays on the screen, from refreshing the media library to planning in-store campaigns and preparing seasonal playlists.

What I like about the Grok platform is that I can use it for both the technical work and the creative work behind the display. Grok is easy to brainstorm with when I’m planning an event or shaping an idea. Grok Build makes it easier to understand the code, make a focused change, and test it. Grok Bot is especially useful for keeping a job moving when it takes several steps. When I reported the offline warning on the lobby TV, Grok Bot helped investigate and coordinate the work, and Grok Build helped turn that report into a tested update we installed at the studio. That’s the workflow I want to keep using as the project grows.
