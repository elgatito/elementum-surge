+++
title = "Use Elementum from outside"
description = "The Web UI, the TV and Android apps, servers and Docker, the JSON API, AI assistants, Jellyfin, and how to keep it safe"
weight = 4
menuPre = "<i class='fas fa-fw fa-plug'></i> "
+++

Elementum is a server: everything it does can be used over HTTP, by Kodi and by anything else on your network.
This section is for people who want to use Elementum in a browser, on a phone, on a TV or in Jellyfin, control it from another app or a script, or run it on a server.

| I want to | See |
|---|---|
| Use Elementum on a computer or a phone | [Web UI]({{% relref "web-ui.md" %}}) |
| Watch on a Samsung or LG TV | [TV app]({{% relref "tv-app.md" %}}) |
| Use it on an Android phone or tablet, with a native player | [Android app]({{% relref "android-app.md" %}}) |
| Run Elementum on a NAS or a server | [Docker and servers]({{% relref "servers.md" %}}) |
| Write an app or a script | [JSON API]({{% relref "json-api.md" %}}) |
| Let an AI assistant use Elementum | [AI assistants (MCP)]({{% relref "mcp.md" %}}) |
| Watch in Jellyfin | [Jellyfin]({{% relref "jellyfin.md" %}}) |

## One port, several interfaces

Elementum listens on one port, `65220` by default (`-localPort`, and `-localHost` to pick the address).
On it:

| Path | What | For |
|---|---|---|
| `/api` | The [JSON API]({{% relref "json-api.md" %}}), with an OpenAPI contract and Swagger UI at `/api/docs`. | Apps, scripts and integrations. **Use this.** |
| `/web/` | The [Web UI]({{% relref "web-ui.md" %}}). `/` opens it too. | A browser on your network. |
| `/mcp` | The [MCP server]({{% relref "mcp.md" %}}), since 0.1.126. | AI assistants. |
| `/api/stream/...`, `/api/hls/...`, `/files/...` | The files being played, with HTTP Range, and films that are converted while they play. | Players. |
| Everything else | Routes of the Kodi add-on: they answer with Kodi list items and open Kodi dialogs. | The Kodi add-on only. They change with the add-on, don't build on them. |

## Web UI

The [Web UI]({{% relref "web-ui.md" %}}) is Elementum in a browser: browse, search and play, manage torrents, watch TV channels, change the settings and upload a log.
Open `http://<elementum address>:65220/web/`.

## Logging in

Elementum has one optional login, `-localLogin` and `-localPassword`. In Kodi it is _Elementum → Configure → Addon Startup → Authorization → Remote host login / password_.

- Without a login, everyone who can reach the port can use everything.
- With a login, every interface asks for it with HTTP Basic auth: the JSON API, the Web UI, the MCP server and the Kodi routes.
  The JSON API answers a missing or wrong login with a JSON `401` and no `WWW-Authenticate` header, so browsers show no login popup.
- Playback links of the JSON API (`/api/stream/...`, `/api/hls/...`) need no login: they can't be guessed and stop working later, see [Playback]({{% relref "json-api.md#playback" %}}).

## Security

Elementum is made for a network you trust, like your home network.

- **Set a login** on any network you do not fully trust, and never expose the port to the internet. Use a VPN to reach it from outside.
- A web page you visit cannot use Elementum's Kodi routes, the Web UI or the MCP server through your browser: Elementum refuses requests a browser makes
  for another site. The JSON API is open to every origin (CORS), as apps need it, so a login is what protects it.
  Only its settings and IPTV calls (`/api/settings`, `/api/iptv`) are refused to web pages other than the Web UI and the TV apps.
- `/files/` has no login, so that players can open the files Elementum serves.
- Notifications sent to API clients can contain file paths or addresses from error messages.
- The [settings file]({{% relref "/configuration/elementum/command-line.md#settings-file" %}}) and the built-in search's `providers/settings.json` hold tokens and passwords: keep them private.

{{% pages description="true" display="cards" %}}
