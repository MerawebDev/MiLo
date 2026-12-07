# MiLo beta — feedback and issue tracker

MiLo is a free, independent Android TV client for your own or authorised shared Plex libraries. It started as a personal hobby project. Suggestions, bug reports and feedback from other users are welcome.

This repository is the public place to **report bugs, suggest features and follow fixes**. It contains project information and feedback templates. The application's source code is not published here.

## Get MiLo

- [Download the latest beta APK](https://github.com/MerawebDev/MiLo/releases)
- [All published releases](https://github.com/MerawebDev/MiLo/releases)
- [MiLo website](https://merawebdev.com/)
- [Zidoo community thread](https://forum.zidoo.tv/index.php?threads/beta-milo-free-plex-client-with-native-zidoo-playback-intro-skip-and-next-episode.104401/)
- Contact: [admin@merawebdev.com](mailto:admin@merawebdev.com)

MiLo is currently a beta. Android 8.0 or newer, a Plex account and access to a Plex server are required. MiLo does not include films, television programmes or a streaming subscription.

## Install or update

1. Open the [beta releases](https://github.com/MerawebDev/MiLo/releases), choose the newest version and download the APK under **Assets**. For 0.7.14, use **MiLo-0.7.14-Android-TV.apk** on both Zidoo and NVIDIA Shield.
2. Transfer the APK to your device and open it with a file manager. Allow that file manager to install apps if Android asks.
3. If MiLo is already installed, choose **Update**. Do not uninstall it first: uninstalling removes the app's local settings and data. Android can update an existing copy only when its package and signing certificate match.
4. Open MiLo, link your Plex account if this is your first installation, and select the libraries you want to use.

The **Automatic** player setting selects the native Zidoo player on compatible Zidoo devices and MiLo's built-in player on NVIDIA Shield. You can also choose the player under **Settings → Playback → Player**. Zidoo firmware controls the native player's audio/video capabilities; a Zidoo-specific filename is not a separate video engine.

New beta downloads and version-specific notes are published on the [Releases page](https://github.com/MerawebDev/MiLo/releases). Check the version and checksum shown there before installing.

## What it does

- Uses Zidoo's native player for original-file playback on compatible Zidoo devices. On NVIDIA Shield and other Android TV devices, MiLo has its own player.
- Offers Continue Watching, resume, playback source/version selection and next-episode playback.
- Can skip intros and move to the next episode at the credits, using markers supplied by your Plex server.
- Combines selected libraries from multiple servers into custom groups, such as Movies, TV Shows or Kids. Unwanted libraries can be hidden.
- Caches artwork locally, supports artwork preloading, and offers Full HD or 4K artwork requests where the source provides it.
- Includes personal collections, Watch Later and watch history.
- Provides subtitle language selection and configurable text appearance in MiLo's built-in player.

MiLo has been tested on NVIDIA Shield and Zidoo Z3000 Pro. Compatibility with every model, firmware, file or audio/video format is not guaranteed. Please include your device and firmware when reporting problems.

## Send useful feedback

[Report a bug or suggest a feature](https://github.com/MerawebDev/MiLo/issues/new/choose). Before creating an issue, [search existing reports](https://github.com/MerawebDev/MiLo/issues) about the same problem.

For a bug, include the MiLo version, device model, firmware/Android version, selected player and exact steps to reproduce it. A short video or screenshot can help with navigation problems.

**Issues and attachments are public.** Remove Plex tokens, passwords, email addresses, private server addresses, file paths and personal viewing information. Do not upload a media file or a complete unreviewed log. Use [email](mailto:admin@merawebdev.com) for sensitive reports instead.

See [known limitations](KNOWN_LIMITATIONS.md), [release notes](CHANGELOG.md) and [contribution guidance](CONTRIBUTING.md).

MiLo is an independent project and is not affiliated with Plex, Zidoo or NVIDIA. Their names belong to their respective owners.
