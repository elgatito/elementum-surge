+++
title = "FAQ"
description = "Frequently asked questions"
weight = 1
aliases = ["/getting-started/faq/"]
+++

### Searches find nothing

* Check which search Elementum uses: _Elementum → Configure → Providers → Search torrents with_ ([details]({{% relref "/burst/_index.md#which-search-is-used" %}})).
* Since 0.1.122 that is the built-in search by default, also if you used Burst before. Import Burst's settings, or choose _Provider add-ons_ to keep using it.
* With the built-in search, open _Built-in search settings_ in Elementum's main menu: the first two lines show the providers in use.
  Private providers marked _no login yet_ are not searched.
* Results are filtered as in Burst: names without a resolution or release type are dropped, and so are CAM and TeleSync releases.
  Change it in _Built-in search settings → Release type_ or _Filtering_.
* A site that answers with a check page (Cloudflare) needs [cookie sync]({{% relref "/burst/cookie-sync.md" %}}).

### Can Elementum run without Kodi?

Yes, since 0.1.120: on a server, in Docker, or for the [Web UI]({{% relref "/integrations/web-ui.md" %}}), the TV app and other apps. See [Ways to run Elementum]({{% relref "/getting-started/ways-to-run.md" %}})
and [Use Elementum from outside]({{% relref "/integrations/_index.md" %}}).

### How do I open the Web UI?

Open `http://<elementum address>:65220/web/` in a browser. _Elementum → Status_ in Kodi shows the address. See [Web UI]({{% relref "/integrations/web-ui.md" %}}).

### How do I send a log?

Set _Log level_ to _Debug_ in Elementum's settings, repeat the problem, then press _Upload the log_ in the Web UI (_Settings → Support_) or one of the upload buttons
in Kodi (_Elementum → Configure → Advanced_). Add the link you get to your issue. See [Making a log file]({{% relref "log.md" %}}).

### Can I use Elementum with Jellyfin?

Yes, since 0.1.121 Elementum's library can be shown in Jellyfin and played from there. See [Jellyfin]({{% relref "/integrations/jellyfin.md" %}}).

### Can I watch on my TV without Kodi?

Yes, on Samsung TVs with the [TV app]({{% relref "/integrations/tv-app.md" %}}), and on LG TVs experimentally. It talks to an Elementum running elsewhere on your network.

### Watched status from Trakt is not shown, "resume N seconds earlier" doesn't work, etc.

Enable these options in Elementum (you don't need to set up the library in Kodi unless you want to):

* "Enable library integration with Kodi"
* "Enable Kodi library synchronization"
* "Enable synchronization while playback"

### How to use "files" storage on Android

The "Download path" has to be inside the Kodi data directory, e.g. `Android/data/org.xbmc.kodi/files/downloads`.

### Download is slow at the start on Android with "files" storage

If you use an external HDD, format it as internal storage.
With NTFS it takes a long time to create a new big file, which is why the download is slow at the beginning.

### What exactly do all these limits mean?

* [share_ratio_limit](https://www.libtorrent.org/reference-Settings.html#share_ratio_limit)
* [seed_time_ratio_limit](https://www.libtorrent.org/reference-Settings.html#seed_time_ratio_limit)
* [seed_time_limit](https://www.libtorrent.org/reference-Settings.html#seed_time_limit)

### Slow download speed

* Read this guide: [Optimizing your internet connection](https://help.bittorrent.com/support/solutions/articles/29000033439-optimizing-your-internet-connection-connection-guide-).
* Check the UPnP table on your router to see if Elementum's ports are there (the default range is 6891-6899).
* Try different settings on the "BitTorrent" tab.

### How to use Elementum integration with the Kodi library

* Enable these options in Elementum:
  * "Enable library integration with Kodi"
  * "Enable Kodi library synchronization"
  * "Enable synchronization while playback"
* Add `elementum_library/Movies/` as a Movies source in the library.
* Add `elementum_library/Shows/` as a TV Shows source in the library.
* You might find the [Context add-on]({{% relref "/context/_index.md" %}}) useful as well.

### How to use Elementum on Android 4.4

You have to use the old version [0.1.41](https://github.com/elgatito/plugin.video.elementum/releases/tag/v0.1.41). More details are [here](https://github.com/elgatito/plugin.video.elementum/issues/576).
