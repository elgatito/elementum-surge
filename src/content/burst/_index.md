+++
title = "Torrent search"
description = "The built-in search, the Burst add-on, providers and private trackers"
weight = 3
menuPre = "<i class='fas fa-fw fa-magnifying-glass'></i> "
+++

When you play a movie or an episode, Elementum searches torrent sites (trackers, called **providers**) for it.
There are two ways it can search, and both use the same providers:

- **The built-in search**, the default since Elementum 0.1.122. Elementum searches the providers itself, with no Kodi and no other add-on.
  It works in every [way to run Elementum]({{% relref "/getting-started/ways-to-run.md" %}}), including on a server, in the [Web UI]({{% relref "/integrations/web-ui.md" %}}) and for the TV and Android apps.
  See [Built-in search]({{% relref "builtin.md" %}}).
- **The Burst add-on** (`script.elementum.burst`), a Kodi add-on that searches for Elementum when Kodi asks it.
  Choose providers in _Add-ons → Program add-ons → Elementum Burst → Configure_; all its settings are in [Configuration → Burst]({{% relref "/configuration/burst.md" %}}).
  Other Kodi add-ons named `script.elementum.*` work the same way.

Both know the same providers: Burst's `providers.json` is shipped with Elementum too, so a provider fixed in Burst is fixed in both.
Private trackers need a login, a passkey, or browser cookies through [cookie sync]({{% relref "cookie-sync.md" %}}).

## Which search is used

_Elementum → Configure → Providers → Search torrents with_ (`providers_source`):

| Value | Searches with |
|---|---|
| **Automatic** (default) | The built-in search. Before 0.1.122: Kodi provider add-ons while Kodi is connected, the built-in search otherwise. |
| **Built-in search** | The built-in search. |
| **Provider add-ons** | Only Kodi provider add-ons like Burst. Elementum installs Burst if it is missing. |
| **Both** | Both; their results are merged. Elementum installs Burst if it is missing. |

If you used Burst before 0.1.122, Elementum offers to import its settings on the first search, see [Coming from Burst]({{% relref "builtin.md#coming-from-burst" %}}).
To keep searching with Burst, choose _Provider add-ons_.

During the move from Burst to the built-in search both are kept up to date. When everybody uses the built-in search, Burst will be retired.

Burst is a fork of Quasar Burst.

{{% pages description="true" display="cards" %}}
