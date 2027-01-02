+++
title = "Installation"
description = "Install Elementum in Kodi"
weight = 1
+++

## 1. Allow remote control in Kodi

Elementum talks to Kodi through its remote control interface (to update the library, add the repository and more).

Open _Settings → Services → Control_ and enable both **Application control** options.

![Kodi Services settings](/screenshots/install1.png)

![Both remote control options enabled](/screenshots/install2.png)

> [!NOTE]
> If one of the options was off, restart Kodi after enabling it.

## 2. Install the repository

Download the **ElementumOrg repository** zip from [Downloads]({{% relref "platforms-page.md" %}}),
then in Kodi open _Add-ons → Install from zip file_ and choose the downloaded file.

The repository works on any platform and keeps Elementum, Burst and Context up to date.

## 3. Install the add-ons

Open _Add-ons → Install from repository → ElementumOrg repository_ and install:

- **Elementum** (_Video add-ons_): the add-on itself.
- **Elementum Burst** (_Program add-ons_, optional): an add-on that searches torrent providers. Since 0.1.122 you don't need it: Elementum searches with its
  [built-in search]({{% relref "/burst/builtin.md" %}}). See [Which search is used]({{% relref "/burst/_index.md#which-search-is-used" %}}).
- **Elementum Context** (_Context menus_, optional): adds "Elementum" items to the context menu of your Kodi library.

You can also install the Elementum zip from [Downloads]({{% relref "platforms-page.md" %}}) directly. Use the _all-in-one_ zip, it works on every platform.

Elementum is now in _Add-ons → Video add-ons_:

![Elementum main menu](/screenshots/install3.png)

## Next steps

- Choose where to search: _Built-in search settings_ in Elementum's main menu. Some public providers are on already; private ones need your login.
- Go through the [settings]({{% relref "/configuration/elementum/kodi-settings.md" %}}), especially _General → Storage_ and the _Tracking_ service.
- Open the [Web UI]({{% relref "/integrations/web-ui.md" %}}) on your computer or phone: settings and torrents are easier to manage there.
  For an Android phone or tablet there is an [app]({{% relref "/integrations/android-app.md" %}}), for Samsung and LG TVs the [TV app]({{% relref "/integrations/tv-app.md" %}}).
- If something doesn't work, check the [FAQ]({{% relref "/help/faq.md" %}}) or [get help]({{% relref "/help/_index.md" %}}).
