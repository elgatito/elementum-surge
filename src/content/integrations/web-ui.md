+++
title = "Web UI"
description = "Elementum in your browser: browse, search, play, torrents, TV channels, settings and logs"
weight = 1
+++

The Web UI is Elementum in a browser, on a computer, a tablet or a phone. Find a movie or a show, play it in the browser or in Kodi,
manage torrents and change every setting. It works **with and without Kodi**.

It is built into Elementum since **0.1.123**: there is nothing to install. It is the browser version of the [TV app]({{% relref "tv-app.md" %}}),
and what the [Android app]({{% relref "android-app.md" %}}) shows. All of them are from the same project, [elementum-tv](https://github.com/ElementumOrg/elementum-tv). Older versions had a simpler page, only for torrents.

![Torrents in the Web UI](/screenshots/webui-torrents.png)

## Open it

Open **`http://<elementum address>:65220/web/`** in a browser.

- On the machine that runs Elementum: `http://127.0.0.1:65220/web/`.
- From another device: use the IP address of the machine that runs Elementum. In Kodi, _Elementum → Status_ shows it.
- By name: turn on _Elementum → Configure → Addon Startup → Make Elementum available at elementum.local in the local network_
  (off by default, since 0.1.121), restart Elementum and open `http://elementum.local:65220`.
  In Docker this needs the `host` network.

If Elementum has a [login]({{% relref "_index.md#logging-in" %}}), the browser asks for it.

> [!WARNING]
> Without a login, everyone on your network can use the Web UI, change the settings and delete files. Set one if you don't trust everybody there,
> and never open the port to the internet. See [Security]({{% relref "_index.md#security" %}}).

## What is in it

| Page | What you can do |
|---|---|
| **Home** | Next up, trending and your watchlist. |
| **Movies**, **TV Shows** | Lists (popular, trending, top rated, most voted, IMDB Top 250, random and more) and genres, as posters or as a list. |
| **Library** | Elementum's library, filtered by genre, country, language and watched status, and sorted. |
| **TV channels** | [IPTV playlists and a TV guide](#tv-channels). |
| **Torrents** | [Everything about torrents](#torrents). |
| **Trakt Movies**, **Trakt Shows** | Watchlist, collection, lists, charts and calendars. The name is that of your tracker: Trakt, Simkl, MDBList or Scrob. |
| **Search** | Movies and shows, _Advanced search_ (title, years, genres, countries, languages, cast), and torrents by any text. |
| **Settings** | [Settings, storage and support](#settings). |

Right-click a poster, or press **⋮** on it, to add it to the library, the watchlist or the collection, or to mark it as watched.

## Play something

1. Open a movie or an episode and choose _Find streams_. If Elementum already has a torrent for it, it offers that one first.
2. Choose a stream, then:
   - **Play here** plays it in the browser.
   - **Play in Kodi** plays it in a connected Kodi. With several, you choose which.
   - **Download** adds the torrent without playing it.

With no providers set up, the search finds nothing: choose them in _Settings → Built-in search settings_ ([Built-in search]({{% relref "/burst/builtin.md" %}})).

### Keys in the player

| Key | Action |
|---|---|
| Space | Play or pause |
| Left, Right | Seek 10 seconds back or forward. With Elementum 0.1.126 or older only until the controls were hidden once, then they move between the buttons. |
| Escape | Close the player |
| Up, Down, Page Up, Page Down | While a TV channel plays: the previous or next channel |
| Hold Enter | While a TV channel plays: the list of channels |

To seek, click the progress bar, or use _−10 s_ and _+10 s_. A double click switches to full screen and back.

### Audio and subtitles

_Audio_ and _Subtitles_ in the player list the tracks inside the film, and the **separate audio and subtitle files** of the torrent that belong to it,
for example another dub in an `.mka` file. Elementum downloads such a file when you choose it. This needs Elementum 0.1.126.

- Browsers don't show the subtitles inside a film that plays as it is, only those of a film that is [converted](#films-your-device-cannot-play), and separate files.
  The [Android app]({{% relref "android-app.md" %}}) and the [TV app]({{% relref "tv-app.md" %}}) on Samsung show them in both cases, on LG it depends on the TV.
- Subtitles that are pictures (PGS, VobSub) are missing while a film is converted.

### Films your device cannot play

Since 0.1.126 Elementum converts what your browser, phone or TV cannot play, while it plays. You don't have to do anything:
the app tells Elementum what the device can play, and only the rest is converted.

| What | For example | Work for the computer with Elementum |
|---|---|---|
| The sound | DTS and TrueHD in browsers and on most TVs | Little. The picture stays as it is. |
| The picture | 10-bit H.264, HEVC in browsers without it, HDR and Dolby Vision on devices without them | Much. It becomes H.264 without HDR, 1080p at most. |

- **A weak computer**, like a Raspberry Pi or a TV box, can be too slow to convert the picture. Elementum then lowers it to 720p and 480p by itself,
  and the player may still stop to buffer. Choose a stream your device can play, or play it in Kodi.
- **The graphics card** helps on Windows and Linux x64, when it can. Elementum tries it and goes on without it if its picture is wrong.
- Kodi and Jellyfin always get the file itself. TV channels and leftover files are not converted.

To change it, open _Elementum settings → General → Playback → Convert films the Web UI cannot play_:
_On_, _On, without the graphics card_ (if the picture has errors), or _Off_. _Off_ also turns off the separate audio and subtitle files.

## Torrents

- _Add Torrent_ takes a magnet, the address of a `.torrent` file, or the file itself. If it has several files, you choose what to download.
- See progress, speed, peers and ratios. Sort the list, and pause, resume or remove one, several or all.
- Open a torrent to switch its files on and off, check its data again, play it in Kodi, or _Assign to a movie or episode_:
  playing that item then uses this torrent instead of searching.
- _Torrents history_ has earlier torrents, to download or play again.

## TV channels

Play channels of your own IPTV playlists. Elementum comes with no channels.

1. In _TV channels_, press _Add playlist_ and enter the address of an M3U playlist, the path of a file on the computer with Elementum, or upload a file.
2. For a TV guide, open _Playlists and TV guide_, press _Add TV guide (XMLTV)_ and add it the same way.

Playlists are read again every 6 hours and guides every 12, files when they change. An uploaded file does not update itself.
_TV channels_ opens where you left it: the playlist, the group, the sorting and the last channel. Page Up and Page Down turn pages of the list.
While a channel plays, hold Enter to choose another one from a list. A paused channel is closed, as IPTV providers limit parallel streams.

## Settings

![Settings in the Web UI](/screenshots/webui-settings.png)

| Entry | What it is for |
|---|---|
| **Kodi** | Which Kodi gets what you start here, when several are connected. |
| **Language** | The language of the Web UI and of all TV apps connected to this Elementum. |
| **Theme** | _Dark_, _Light_, or _Automatic_: as in the system of each computer or phone (a TV stays dark then). Used by all apps connected to this Elementum, like the language. The player is always dark. Since 0.1.126. |
| **Tracker** | Choose Trakt, Simkl, MDBList or Scrob, and link your account with a code. |
| **Elementum settings** | All [settings of the add-on]({{% relref "/configuration/elementum/kodi-settings.md" %}}), without Kodi too. They are saved where Elementum reads them: in Kodi or in the [settings file]({{% relref "/configuration/elementum/command-line.md#settings-file" %}}). |
| **Built-in search settings** | Providers, logins, filters and [cookie sync]({{% relref "/burst/cookie-sync.md" %}}). |
| **Storage** | Disk usage, and files in the download folder that belong to no torrent, to play or delete. Check them first: some may be your own. |
| **Support** | Links to this website and to reporting an issue, and [uploading a log]({{% relref "/help/log.md#upload-it-from-the-web-ui" %}}). |
| **What's new** | Changes in the Web UI and in Elementum. |

Elementum's questions and notifications appear in the Web UI for what you start there, and all of them when no Kodi is connected.

## Troubleshooting

- **The page does not open:** check that Elementum runs, the address and the port, and that a firewall does not block port `65220`.
- **`elementum.local` does not open:** use the IP address. Not every device or network supports such names.
- **It looks different, or shows only torrents:** Elementum is older than 0.1.123, [update it]({{% relref "/getting-started/updating.md" %}}).
- **A film has no picture or no sound, or stops all the time:** see [Films your device cannot play](#films-your-device-cannot-play).
- **Play in Kodi says that no Kodi is connected:** start Kodi and allow [remote control]({{% relref "/getting-started/installation.md#1-allow-remote-control-in-kodi" %}}).
- **Something else:** [upload the log]({{% relref "/help/log.md" %}}) and [report it]({{% relref "/help/report-issue.md" %}}).
