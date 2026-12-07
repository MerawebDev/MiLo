# Release notes

## 0.7.14 beta

- Added 184 selectable subtitle languages, searchable by English, Estonian and native names and language codes.
- Improved language matching between Plex metadata, saved subtitle choices and Zidoo track labels.
- Added library sidebar reordering: hold OK on an entry, or use Settings → Appearance → Sidebar order.
- Added independent controls for poster titles and years, plus a Posters only option. Watched badges and progress remain visible.
- Enlarged action/play icons by default, with Compact, Standard and Large button options. Long action rows can scroll.
- Added short page/sidebar transitions that respect the system animation setting and MiLo's Menu animations switch.
- Added light grey subtitle text in MiLo's built-in player. Zidoo native subtitle styling remains in Zidoo's player menu.
- Improved Plex trailer retrieval, including nested extras, provider clips and Plex HLS where needed, with a YouTube fallback. Trailers use MiLo's built-in player; the main feature returns to the configured player.
- Preserved restart/resume choices through cinema trailer queues.

Build validation: 530 unit tests passed, with no failures, errors or skips. The debug build and lint checks passed. These checks do not establish that every feature or media file works on physical devices; beta feedback is welcome.

Find APKs that have been published on the [Releases page](https://github.com/MerawebDev/MiLo/releases). These notes also preserve selected development history; they are not a claim that every earlier build was publicly distributed.

## 0.7.13 beta

The initial Zidoo community beta introduced the public feedback thread. Its advertised features include native Zidoo playback, Plex-marker intro/credits skipping, resume, multi-server library groups, local artwork caching, source/version selection and personal lists.

- Added a choice of Full HD or 4K artwork requests and a control to clear the local artwork cache.
- Clearing the artwork cache cancels relevant work safely; artwork can be downloaded again when needed.

## 0.7.11 beta

- Simplified intro and credits skipping to separate On/Off choices, suitable for native Zidoo playback without MiLo's interactive Ask prompt.
- Existing explicit Off/On choices are retained. The former Ask setting migrates to On.

## 0.7.10 beta

- Kept the sidebar open during asynchronous screen updates and preserved focus until the user closes it or selects a destination.
- Restored missing episode intro/credits metadata for the selected episode.
- Confirmed native-player seek position and retried an ignored intro skip instead of trusting an acknowledgement alone.
- Displayed older cached artwork while refreshing it separately in the background.

## 0.7.9 beta

- Improved next-episode handoff at Plex credit markers, including when next-episode metadata arrives late.
- Preserved cancellation, Auto Play Off and manually selected countdown lengths.
- Used the next episode's own bookmark and kept the outgoing episode's completion/bookmark state consistent with the accepted transition.
- Improved native-player track initialisation and preserved manual exits from playback.

## Earlier development milestones

These summaries are taken from the project's recorded release notes. Their original test and deployment details are not reproduced here.

- **0.6.5:** Added direct My collections and Watch history entries to the left menu.
- **0.6.4:** Enabled automatic artwork preloading by default, with progress and cache limits; added personal movie collections and local MiLo watch history.
- **0.6.2:** Restored the selected item and scroll position when returning from details; improved grid focus stability while loading more items.
- **0.6.1:** Reduced background changes during fast catalogue navigation, preserved poster focus during data updates, and replaced the prominent watched label with a checkmark.
- **0.6.0:** Added local loading diagnostics, cached display metadata, bounded playback-source recovery, Watch Later, followed series and configurable Home rows.
- **0.5.5:** Added a shared selected-library index for rating sorting and generated collections, persistent catalogue snapshots, and detail updates that preserve loaded artwork and focus.
- **0.5.1:** Made Recently released the initial Movies/TV tab; grouped matching series across selected libraries with source selection; added artwork-preload progress and artwork cache location choices.
- **0.4.1:** Improved multi-server movie-version discovery and source handling.
- **0.4.0:** Introduced combined libraries from selected Plex servers, with per-library inclusion settings.
- **0.3.8:** Added seek preview thumbnails, chapters, Plex Home profile selection and improvements to subtitle memory.
- **0.3.7:** Improved Continue Watching refresh, next-episode completion handling and resume timeline updates.
- **0.3.6:** Added subtitle colours, remembered subtitle language, app text scaling and clearer fanart.
- **0.3.5:** Improved recent episode presentation, cached cast portraits and introduced MiLo's dog branding.
- **0.3.4:** Restored full-resolution fanart decoding up to the artwork source/request limit used by that version.
- **0.3.3:** Reduced memory pressure on constrained devices and improved source/playback handling.

Detailed per-version change notes were not preserved for every intermediate beta. Missing entries are omitted rather than reconstructed from guesses.
