+++
title = "TV app"
description = "Elementum on Samsung and LG TVs: install, connect, use the remote"
weight = 2
+++

The Elementum TV app is a front-end you control with the TV remote. Browse movies and shows, search, pick a stream and play it on the TV.
It does not run Elementum itself: it talks to an Elementum on your network through the [JSON API]({{% relref "json-api.md" %}}).
The app is a separate project, [ElementumOrg/elementum-tv](https://github.com/ElementumOrg/elementum-tv), with [screenshots](https://github.com/ElementumOrg/elementum-tv#readme) on its page. It is also where the [Android app]({{% relref "android-app.md" %}}) for phones and tablets comes from.

## Ways to use it

| Where | How |
|---|---|
| Samsung TV | [Install the `.wgt`](#samsung) |
| LG TV | [Install the `.ipk`](#lg), experimental |
| Android phone or tablet | [Android app]({{% relref "android-app.md" %}}) |
| Computer, iPhone or iPad | Nothing to install: the same app is Elementum's [Web UI]({{% relref "web-ui.md" %}}) |
| Android TV and other devices with Kodi | Use [Elementum in Kodi]({{% relref "/getting-started/installation.md" %}}): the Android app is not made for TVs |

> [!WARNING]
> **LG (webOS) support is experimental.** Nobody has tested it on a real LG TV yet. If you try it, please
> [report how it went](https://github.com/ElementumOrg/elementum-tv/issues/new/choose) (see [Reporting problems](#reporting-problems)).

## Requirements

- **Elementum 0.1.126 or newer** for the app 0.7.0, on port `65220` by default. The app warns you about an older one, where some things don't work,
  and cannot connect to versions before 0.1.120.
  Elementum can run as the Kodi add-on, on a server or in [Docker]({{% relref "servers.md" %}}), as long as the TV can reach it on the local network.
- **Kodi is optional.** Without it, Elementum uses its [built-in search]({{% relref "/burst/builtin.md" %}}), which you set up from the TV
  (_Settings → Built-in search settings_).
- A TV model of one of these:

| Platform | TV | Package |
|---|---|---|
| Samsung (Tizen) | Tizen 4.0 or newer (2018 models and later) | `.wgt` |
| LG (webOS) | webOS 4.0 or newer (2018 models and later). **Experimental.** | `.ipk` |

Both packages are on [GitHub Releases](https://github.com/ElementumOrg/elementum-tv/releases/latest).
The app is in no TV store, so you install it yourself ("sideload").

## Install

These are the recommended ways. The other ones (Tizen CLI, `ares-*` tools, rooted LG TVs) and help with installation errors are in
[INSTALL.md](https://github.com/ElementumOrg/elementum-tv/blob/main/INSTALL.md) in the app's repository.

### Samsung

You need a computer in the same network as the TV, and a free Samsung account.

1. **Turn on Developer Mode on the TV.** Open _Apps_ and type `12345` on the remote (without number keys: press _123_ and type it on the screen).
   Switch _Developer mode_ to _On_, enter the IP address of your computer as _Host PC IP_, and restart the TV.
2. **Install [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases/latest)** on the computer.
3. **Install:** in Apps2Samsung choose the TV, then **Elementum** from the catalog, and press _Install_.
   A new release is in the catalog within a few hours. To have it sooner, download `Elementum-<version>.wgt` from the
   [latest release](https://github.com/ElementumOrg/elementum-tv/releases/latest) and choose that file.
   The first time it asks you to sign in to your Samsung account, to create a certificate for your TV. The TV must be online.
4. Start **Elementum** from the TV's apps.

### LG

You need a computer in the same network as the TV, and a free [LG developer account](https://webostv.developer.lge.com).

1. **Turn on Developer Mode on the TV.** Install the _Developer Mode_ app from the LG Content Store, sign in, and turn on _Dev Mode Status_. The TV restarts.
   Open the app again and turn on _Key Server_. Keep it open: it shows the IP address and the passphrase for the next step.
2. **Install [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop)** on the computer and add the TV.
3. **Install:** download `Elementum-<version>.ipk` from the [latest release](https://github.com/ElementumOrg/elementum-tv/releases/latest) and install it in Dev Manager.
4. Start **Elementum** from the TV's apps.

> [!NOTE]
> The Developer Mode session **expires**, and the TV then removes the app. Extend it in the _Developer Mode_ app from time to time, while the TV is online.
> Rooted TVs with Homebrew Channel don't have this limit.

## First start

The app asks where Elementum is:

- **Address** and **port** of the machine that runs Elementum (`65220` by default). It is the address in your network, like `192.168.1.10`, not `127.0.0.1`.
  In Kodi, _Elementum → Status_ shows it.
- **Login** and **password**, if you set a login in Elementum. See [Logging in]({{% relref "_index.md#logging-in" %}}).

You can change them later in _Settings_. Then, if you use Elementum without Kodi:

1. Choose providers in _Settings → Built-in search settings_.
2. Choose a tracker and link your account in _Settings → Tracker_, if you use one: the TV shows a code to enter on your phone or computer.

Typing is easier in the [Web UI]({{% relref "web-ui.md" %}}): it changes the same settings of the same Elementum.

## What it does

- Home rows (next up, trending, watchlist), and a library with filters and sorting.
- Browse movies and shows, search and advanced search, details, seasons and episodes, actor pages.
- Posters show badges (library, collection, watchlist, watched) and progress.
- Lists, watchlist and collection of your tracker (Trakt, Simkl, MDBList, Scrob), and Trakt's charts and calendars.
- A stream list with quality, codec, audio, size, seeds and provider.
- A player with seek and resume, and audio and subtitle switching, [separate files]({{% relref "web-ui.md#audio-and-subtitles" %}}) of the torrent included.
- Films the TV cannot play are [converted by Elementum]({{% relref "web-ui.md#films-your-device-cannot-play" %}}) while they play, for example DTS sound.
- [TV channels]({{% relref "web-ui.md#tv-channels" %}}) from IPTV playlists, with a TV guide. The list opens where you left it: playlist, group, sorting and the last channel.
- Torrents: progress, speed and peers, pause, resume, remove, choice of files, checking the data, assigning to a movie or episode.
- Elementum's own notifications and questions appear on the TV.
- All of Elementum's settings, and those of the [built-in search]({{% relref "/burst/builtin.md" %}}) (providers, logins of private trackers, filters, cookie sync).
- 22 languages. All but English are machine-drafted. The language you choose is used by all apps of the same Elementum.
- A dark and a light theme (_Settings → Theme_), also for all apps. _Automatic_ is dark on a TV.

Adding torrents by link or file, playing in Kodi, the torrents history and cleaning up leftover files are only in the Web UI and the Android app.

## Remote control

| Key | Action |
|---|---|
| Arrows | Move the focus |
| OK | Open or press |
| Long-press OK | Menu of a movie, show or episode: library, watchlist and collection (movies and shows), mark watched or unwatched. All but the library need a linked tracker such as Trakt. While a TV channel plays: the list of channels. |
| Back | Go back; at the home screen, asks to exit. Closes the player too. While a TV channel plays and its information is shown: hides the information first. |
| Channel up, Channel down | In the list of TV channels: a page up or down. While a TV channel plays: the previous or next channel of the list. |
| Right in the list of TV channels | To the scrollbar, where Up and Down turn pages. Left or OK goes back to the list. |
| Play, Pause | Play or pause |
| Stop | Close the player |
| Fast forward, Rewind | Seek 60 seconds forward or back |
| Left, Right on the progress bar | Seek 10 seconds back or forward (Up from the buttons selects the bar) |
| Green (player) | Next audio track |
| Yellow (player) | Next subtitle track, or off |
| Red | Cancel what Elementum shows the progress of |
| Magic Remote pointer (LG) | Click presses. Hovering highlights buttons, sidebar entries and text fields. |

While the on-screen player controls are hidden, the first arrow or OK press only shows them.

## Limitations

- **LG is untested on real TVs.** Whether the subtitles inside a film that is not converted are shown depends on the TV.
  Switching the audio track loads the film again at the same place.
- What a TV model cannot play, Elementum converts. A weak computer can be too slow to convert the picture, see [Films your device cannot play]({{% relref "web-ui.md#films-your-device-cannot-play" %}}).
- The app is only a remote for Elementum: searching, downloading and storing happen on the Elementum machine.

## Security

- Elementum's login is **off by default**, so anyone on your network can use its API. [Set a login]({{% relref "_index.md#logging-in" %}}) and enter it in the app.
- The app stores the Elementum **password in plain text** on the TV.
- Logins of private trackers are sent to Elementum and stored there, not on the TV.
- Notifications on the TV can show file paths and error messages from the Elementum machine.
- Use it only on a network you trust and never expose the port to the internet. See [Security]({{% relref "_index.md#security" %}}).

## Updating

Install the newer release the same way as the first time. Settings are kept.
Update Elementum and the TV app together: a new app may need a newer Elementum.

On a Samsung TV, [TV-Store](https://github.com/Apps2Samsung/TV-Store), Apps2Samsung's catalog as an app on the TV, can update Elementum without a computer.
Its setup is in [INSTALL.md](https://github.com/ElementumOrg/elementum-tv/blob/main/INSTALL.md#automatic-updates). Nobody has tried it with Elementum on a real TV yet.

## Troubleshooting

- **Cannot connect:** the TV and the Elementum machine must be on the same network. Check the address and port, that a firewall does not block the port,
  and that Elementum is 0.1.120 or newer. Opening `http://<address>:65220/api/docs` in a browser on another device shows Elementum's API page (no login needed) if the API is reachable.
- **Login rejected:** enter the same login and password as in Elementum's settings.
- **"Elementum … is too old for this app":** [update Elementum]({{% relref "/getting-started/updating.md" %}}).
- **A film has no sound:** update the app to 0.7.0 and Elementum to 0.1.126, which convert DTS. Check that _Convert films the Web UI cannot play_ is not off
  (_Elementum settings → General → Playback_).
- **No search results:** set up the [built-in search]({{% relref "/burst/builtin.md" %}}) in the app's settings, or choose it in Elementum.
- **The app vanished from an LG TV:** the Developer Mode session expired. Turn it on again, install the app again and extend the session.

## Reporting problems

1. [Upload Elementum's log]({{% relref "/help/log.md" %}}): from the app's _Settings_ (needs the app 0.6.0 and Elementum 0.1.125),
   or from the [Web UI]({{% relref "web-ui.md" %}}) in a browser.
2. Open an issue in [elementum-tv](https://github.com/ElementumOrg/elementum-tv/issues/new/choose) with the link to the log, the TV model,
   and the versions of the app and of Elementum (_Settings → About_).

LG users: use the **LG webOS report** template and say which TV model and webOS version you have and what worked.
