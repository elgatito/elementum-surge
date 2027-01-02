+++
title = "Downloads"
description = "Zip files of all add-ons for every platform"
weight = 3
+++

Install zip files in Kodi with _Add-ons → Install from zip file_. Usually you only need the repository, see [Installation]({{% relref "installation.md" %}}).

## ElementumOrg repository {#repository-downloads}

Works on any platform and installs and updates all add-ons below. Version **{{< version "repository.elementumorg" >}}**.

{{< platforms "repository.elementumorg" >}}

## Elementum {#elementum-downloads}

The add-on itself. Version **{{< version "plugin.video.elementum" >}}**.

- **All platforms** zip contains binaries for every platform. Use it if you are not sure which one you need.
- **Client only** zip has no binary, for [client-server mode]({{% relref "/configuration/elementum/command-line.md#client-server-mode" %}}).

{{< platforms "plugin.video.elementum" >}}

## Burst {#burst-downloads}

Optional torrent search add-on: Elementum has its own [built-in search]({{% relref "/burst/builtin.md" %}}). Version **{{< version "script.elementum.burst" >}}**.

{{< platforms "script.elementum.burst" >}}

## Context {#context-helper-downloads}

Optional context menu add-on, see [Context add-on]({{% relref "/context/_index.md" %}}). Version **{{< version "context.elementum" >}}**.

{{< platforms "context.elementum" >}}

## Jackett {#jackett-downloads}

Optional search provider that uses your own [Jackett](https://github.com/Jackett/Jackett) server, an alternative to Burst. Maintained by [vasilky3](https://github.com/vasilky3/script.elementum.jackett). Version **{{< version "script.elementum.jackett" >}}**.

{{< platforms "script.elementum.jackett" >}}

## TV app {#tv-app-downloads}

Elementum for Samsung (`.wgt`) and LG (`.ipk`) TVs. It is not a Kodi add-on: get it from [GitHub Releases](https://github.com/ElementumOrg/elementum-tv/releases/latest)
and follow [TV app → Install]({{% relref "/integrations/tv-app.md#install" %}}).

## Android app {#android-app-downloads}

Elementum for Android phones and tablets (`.apk`), which connects to an Elementum on your network. It is in the same [GitHub Releases](https://github.com/ElementumOrg/elementum-tv/releases/latest)
as the TV app, see [Android app → Install]({{% relref "/integrations/android-app.md#install" %}}).
To run Elementum in Kodi on an Android device, use the [add-on](#elementum-downloads) instead.

## LT2http {#lt2http-downloads}

Optional, separate from Elementum: a LibTorrent-to-HTTP streaming engine for Kodi, see [LT2http]({{% relref "/lt2http/_index.md" %}}). Version **{{< version "service.lt2http" >}}**.

{{< platforms "service.lt2http" >}}
