+++
title = "Configuration"
description = "Settings of Elementum, Burst and LT2http"
weight = 2
menuPre = "<i class='fas fa-fw fa-sliders'></i> "
+++

Every add-on is configured in Kodi, in _Add-ons → <add-on> → Configure_.
Elementum's settings are also in its [Web UI]({{% relref "/integrations/web-ui.md#settings" %}}) and in the [TV]({{% relref "/integrations/tv-app.md" %}}) and [Android]({{% relref "/integrations/android-app.md" %}}) apps, with and without Kodi.
Elementum and LT2http can also run outside Kodi, then they are configured with command-line options and a settings file.

| Add-on | In Kodi | Outside Kodi |
|---|---|---|
| Elementum | [Kodi add-on settings]({{% relref "elementum/kodi-settings.md" %}}) | The Web UI, or [command-line options and the settings file]({{% relref "elementum/command-line.md" %}}) |
| Elementum's built-in search | _Built-in search settings_ in Elementum's main menu | The Web UI and the TV app, or its [files and the JSON API]({{% relref "/burst/builtin.md" %}}) |
| Burst | [Burst settings]({{% relref "burst.md" %}}) | — Burst is a Kodi script, it only runs inside Kodi |
| LT2http | [Kodi add-on settings]({{% relref "lt2http/kodi-settings.md" %}}) | [Command-line options]({{% relref "lt2http/command-line.md" %}}) of the `lt2http` binary |

All lists are generated from the sources of the latest releases, so they are always in sync with the add-ons.

{{% pages description="true" display="cards" %}}
