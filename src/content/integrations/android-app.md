+++
title = "Android app"
description = "Elementum on Android phones and tablets: install, connect, play with the native player"
weight = 3
+++

The Elementum app for Android phones and tablets shows Elementum's [Web UI]({{% relref "web-ui.md" %}}) and plays video with its own native player.
It does not run Elementum itself: it talks to an Elementum on your network. It is a part of the same project as the [TV app]({{% relref "tv-app.md" %}}),
[ElementumOrg/elementum-tv](https://github.com/ElementumOrg/elementum-tv), since the version 0.7.0.

> [!NOTE]
> The app is new. So far it was tried only on emulators with Android 13 and 16, not on a real phone. Please
> [tell us how it went](https://github.com/ElementumOrg/elementum-tv/issues/new/choose).

## App or browser

The [Web UI]({{% relref "web-ui.md" %}}) works in the browser of a phone too, with nothing to install. The app has what a browser lacks:

- **Sound that browsers don't play:** AC3, E-AC3, DTS and TrueHD play on every phone, the app has its own decoders for them.
- **More formats as they are**, in the decoders of your phone, so Elementum has to [convert]({{% relref "web-ui.md#films-your-device-cannot-play" %}}) less.
- **Audio and subtitle tracks** inside the film can be chosen without loading it again.
- It turns to landscape and hides the bars of the system while a video plays, and remembers the login.

## Requirements

- **Android 8.0** or newer, on a phone or a tablet.
- **Elementum 0.1.126** or newer, on another device in the same network: as the Kodi add-on, on a server or in [Docker]({{% relref "servers.md" %}}). Kodi is optional.
- An up-to-date _Android System WebView_, version 105 or newer. Google Play updates it. With an older one the menu lies over the video.

It is **not made for Android TV**: there it has no icon in the launcher, and nobody tried it with a remote. Use [Elementum in Kodi]({{% relref "/getting-started/installation.md" %}}) on those devices.

## Install

The app is in no store, you install the file yourself:

1. On the phone, download `Elementum-<version>.apk` from the [latest release](https://github.com/ElementumOrg/elementum-tv/releases/latest) and open it.
2. Android asks once to allow installing apps from your browser or file manager. Allow it, and install.
3. Start **Elementum** and enter the address of the device that runs Elementum, like `192.168.1.10`. In Kodi, _Elementum → Status_ shows it.
   - Add the port if it is not `65220`: `192.168.1.10:8080`.
   - Behind a reverse proxy with a certificate, enter the whole address: `https://elementum.example.org`.
4. If Elementum has a [login]({{% relref "_index.md#logging-in" %}}), the app asks for it.

**To update**, install the newer `.apk` over the old one. Your settings are kept.

**To use another Elementum**, choose _Settings → Change server_.

## Use it

Everything in the [Web UI]({{% relref "web-ui.md" %}}) is in the app: browsing, the library, torrents, TV channels and all settings.

![Torrents on a phone, in the light theme](/screenshots/webui-phone.png)

- **Play here** plays on the phone, **Play in Kodi** in a connected Kodi.
- _Audio_ and _Subtitles_ in the player list the tracks inside the film and [separate files of the torrent]({{% relref "web-ui.md#audio-and-subtitles" %}}).
- Playback pauses when you leave the app.
- The phone's theme is used with _Settings → Theme → Automatic_.

## Troubleshooting

- **Cannot connect:** the phone must be in the same network as Elementum, not on mobile data or a guest Wi-Fi. Check the address, the port and the firewall,
  and open `http://<address>:65220/web/` in the phone's browser.
- **No "Change server" in Settings, or no sound with AC3:** Elementum is older than 0.1.126, [update it]({{% relref "/getting-started/updating.md" %}}). The player of the page is used then, not that of the app.
- **The menu lies over the video:** update _Android System WebView_ in Google Play.
- **Something else:** upload the log in _Settings → Support_, and open an issue in [elementum-tv](https://github.com/ElementumOrg/elementum-tv/issues/new/choose) with the link to it,
  the phone's model, and the versions of Android, the app and Elementum.

## Security

- Elementum's login is stored in the app's private storage on the phone.
- Use the app in a network you trust, or over a VPN to your home. Never open Elementum's port to the internet, see [Security]({{% relref "_index.md#security" %}}).
