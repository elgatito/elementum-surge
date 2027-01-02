+++
title = "Report an issue"
description = "Where and how to report a bug, and what to write"
weight = 3
aliases = ["/contribute/report-issue/"]
+++

## 1. Before you report

- Update to the [latest version]({{% relref "/getting-started/updating.md" %}}): the problem may be fixed already, see the [release notes]({{% relref "/release-notes/_index.md" %}}).
- Search the issues of the project below, closed ones too. If yours is there, add your log to it instead of opening another one.
- [Make a log file]({{% relref "log.md" %}}) with debug logging on. **Reports without a log usually can't be solved**, even when the problem seems obvious.

## 2. Where to report

You need a free [GitHub](https://github.com/) account.

| The problem is in | Report it in |
|---|---|
| Elementum: playback, torrents, library, tracking (Trakt and others), settings, the Web UI, the conversion of films, the JSON API, AI assistants (MCP), the built-in search | [plugin.video.elementum](https://github.com/elgatito/plugin.video.elementum/issues) |
| A torrent site (provider) that finds nothing or does not log in, in Burst **or** in the built-in search | [script.elementum.burst](https://github.com/elgatito/script.elementum.burst/issues) |
| The TV app for Samsung and LG, or the Android app | [elementum-tv](https://github.com/ElementumOrg/elementum-tv/issues) |
| The Context add-on | [context.elementum](https://github.com/elgatito/context.elementum/issues) |
| The Docker image | [elementum-docker](https://github.com/ElementumOrg/elementum-docker/issues) |
| The SyncMyCookie browser extension | [sync-my-cookie](https://github.com/ElementumOrg/sync-my-cookie/issues) |
| LT2http | [lt2http](https://github.com/ElementumOrg/lt2http/issues), or [service.lt2http](https://github.com/ElementumOrg/service.lt2http/issues) for its Kodi add-on |
| This website | [elementum-surge](https://github.com/elgatito/elementum-surge/issues) |

Not sure? Use plugin.video.elementum. _Settings → Support → Report an issue_ in the [Web UI]({{% relref "/integrations/web-ui.md" %}}) opens it too.

## 3. What to write

Give the issue a title that says what happens, like "Next episode does not start after a season pack", not "Doesn't work".
Then copy this and fill it in:

```markdown
**What happens, and what should happen instead**

**Steps to repeat it**
1.
2.

**When it happened** (the time, to find it in the log)

**Versions**
- Elementum:
- Kodi (or "without Kodi"):
- Device and system (e.g. NVIDIA Shield, Android 11):
- How Elementum runs (Kodi add-on, server, Docker):
- TV app and TV model, or Android app and phone, if you use them:
- Last version that worked, if you know it:

**Log** (link or attached file)
```

The version of Elementum is in _Elementum → Status_ in Kodi, and in _Settings → About_ in the Web UI and the apps.
A screenshot or a screen recording also helps when something looks wrong.

> [!WARNING]
> Issues and uploaded logs are public. Read [Before you share it]({{% relref "log.md#before-you-share-it" %}}), and never post logins, passkeys or cookies.

## 4. After you report

Watch the issue for questions: GitHub sends them by e-mail. If you are asked to try a newer version, say whether it helped, and add a new log if it didn't.
