+++
title = "Contribute"
description = "Help to improve Elementum"
weight = 9
menuPre = "<i class='fas fa-fw fa-code-branch'></i> "
+++

Elementum is a community-driven open-source project. Pull requests are welcome in every repository:

| Repository | What it is |
|------------|------------|
| [plugin.video.elementum](https://github.com/elgatito/plugin.video.elementum) | The Kodi add-on (Python): menus, settings, translations. |
| [elementum](https://github.com/elgatito/elementum) | The daemon (Go): torrent streaming, library, tracking services. |
| [script.elementum.burst](https://github.com/elgatito/script.elementum.burst) | Burst search add-on and its providers, see [How to add a provider]({{% relref "/burst/create.md" %}}). |
| [context.elementum](https://github.com/elgatito/context.elementum) | Context menu add-on. |
| [elementum-tv](https://github.com/ElementumOrg/elementum-tv) | The [TV app]({{% relref "/integrations/tv-app.md" %}}) for Samsung and LG, and Elementum's [Web UI]({{% relref "/integrations/web-ui.md" %}}) (TypeScript). |
| [elementum-docker](https://github.com/ElementumOrg/elementum-docker) | The [Docker]({{% relref "/integrations/servers.md#docker" %}}) image. |
| [lt2http](https://github.com/ElementumOrg/lt2http) | [LT2http]({{% relref "/lt2http/_index.md" %}}) engine (C++). |
| [service.lt2http](https://github.com/ElementumOrg/service.lt2http) | LT2http Kodi add-on (Python). |
| [elementum-surge](https://github.com/elgatito/elementum-surge) | This website. |

## Translations

Add-on texts are in `resources/language/resource.language.<code>/strings.po` of each add-on. Fix or add a language and open a pull request.
Elementum's own texts are translated in the Elementum add-on too, and copied into the binary: see [Providers, icons and translations]({{% relref "bundled-data.md" %}}),
which also explains how providers and their icons get from Burst into Elementum.

## Documentation

Every page of this site has an edit button at the top. It opens the page source on GitHub, where you can propose a change.
Changes are published with the next site release after they are merged.

## Bugs and ideas

[Report bugs]({{% relref "/help/report-issue.md" %}}) and [suggest features]({{% relref "/help/request-feature.md" %}}) on GitHub.
You can also [support the development]({{% relref "/donate/_index.md" %}}).
