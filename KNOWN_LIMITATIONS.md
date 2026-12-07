# Known limitations

- MiLo is beta software. Some devices, firmware versions and media combinations need more testing.
- Intro and credits skipping need valid Plex markers for the specific episode. MiLo does not detect or generate these markers itself. Availability depends on your Plex server and its configuration.
- The native Zidoo player controls its own subtitle styling. MiLo's built-in subtitle colour, font and positioning settings do not change the native player's subtitle rendering.
- External subtitles downloaded inside MiLo are not currently passed to the native Zidoo player. Use Zidoo's subtitle support during native playback.
- Selecting 4K artwork cannot add detail to a lower-resolution source image. First-time downloads still depend on the source server and network; later views can reuse the local cache.
- Playback and resume behaviour depend on the selected player, device firmware, media and server connection. Please report reproducible differences with the same file and player.
- Trailer availability depends on the Plex extras supplied for a title and supported playback sources. Please report a failing trailer separately from the main feature, and include whether the fallback appeared.

This list describes current project limits, rather than a complete list of open bugs. See [Issues](https://github.com/MerawebDev/MiLo/issues) for individual reports.
