+++
title = "Making a log file"
description = "Collect a log file for a bug report, step by step"
weight = 2
aliases = ["/contribute/log/"]
+++

A log shows what Elementum did when the problem happened. Without it, most problems can't be found.

**In short:**

1. Set _Log level_ to _Debug_ in Elementum's settings.
2. Repeat the problem.
3. Upload the log right away, with a button in Elementum. You get a link.
4. Add the link to your [issue]({{% relref "report-issue.md" %}}).

## Which log

There are two logs. Elementum can upload both:

| Log | What is in it | Send it when |
|---|---|---|
| **Kodi's**, _kodi.log_ | Kodi, all its add-ons, and Elementum when it runs as a Kodi add-on. | You use Elementum **in Kodi**. It is the most complete one. Always send it when Kodi crashes or freezes, or when the problem is in Burst. |
| **Elementum's own**, _elementum.log_ | Only Elementum. | You use Elementum **without Kodi**: on a server, in Docker, with the Web UI, the TV app or the Android app. |

If Elementum runs on one machine and Kodi on another (client mode), send both.

> [!NOTE]
> Elementum writes its own log in every setup, and lets you choose the log to upload, since **0.1.125**.
> Older versions have it only with the `-logPath` option (Docker images from before January 2027 set it), and upload it together with Kodi's.

## 1. Turn on debug logging

### In Elementum

Always do this. The change works at once, without a restart.

- **In Kodi:** _Elementum → Configure → Advanced_, section _Logging_: set _Log level_ to _Debug_.
    ![Log level and upload buttons in Elementum's settings](/screenshots/log7.png)
- **In the [Web UI]({{% relref "/integrations/web-ui.md" %}}), the [TV app]({{% relref "/integrations/tv-app.md" %}}) or the [Android app]({{% relref "/integrations/android-app.md" %}}):** _Settings → Elementum settings → Advanced_, the same setting.
- **In a [settings file]({{% relref "/configuration/elementum/command-line.md#settings-file" %}}):** `"log_level": 3`.

### In Kodi

Do this too when you send Kodi's log:

- Open Kodi _System_ settings.
    ![Kodi System settings](/screenshots/log4.png)
- Switch the settings level to _Expert_.
    ![Expert settings level](/screenshots/log6.png)
- Enable debug logging.
    ![Enable debug logging](/screenshots/log5.png)

Kodi then shows CPU usage and other information on screen. To hide it, create an _advancedsettings.xml_ file in
[Kodi's userdata folder](https://kodi.wiki/view/Userdata) with this content, and restart Kodi:

```xml
<?xml version="1.0" ?>
<advancedsettings>
    <loglevel>2</loglevel>
    <debug>
        <extralogging>true</extralogging>
        <showloginfo>false</showloginfo>
    </debug>
</advancedsettings>
```

## 2. Repeat the problem

Do what caused the problem, and note the time. Then get the log **right away**:

- Only the end of a long log is uploaded. Before 0.1.125 the upload of a long log could fail instead.
- Kodi starts a new log each time it starts. If Kodi crashed or you restarted it, the log you need is _kodi.old.log_, next to _kodi.log_:
  no button uploads it, so [take the file](#take-the-file-yourself).
- If Elementum itself crashed, start it again: since 0.1.125 the reason is added to _elementum.log_ at the next start.

## 3. Get the log

### Upload it from the Web UI

The easiest way, on any computer or phone in your network, with or without Kodi (since 0.1.124). The [Android app]({{% relref "/integrations/android-app.md" %}}) has the same buttons:

1. Open `http://<elementum address>:65220/web/` (see [how to find the address]({{% relref "/integrations/web-ui.md#open-it" %}})) and choose _Settings_.
2. Under _Support_, next to _Upload the log_, press _Elementum_ or _Kodi_. _Kodi_ is there only when a Kodi is connected.
   Elementum 0.1.124 has one button for both.
3. Copy the link that appears.

![Support in the Web UI's settings](/screenshots/webui-settings.png)

### Upload it from Kodi

In _Elementum → Configure → Advanced_, section _Logging_:

| Button | What it uploads |
|---|---|
| **Upload /debug/bundle (with kodi.log) to pastebin** | Kodi's log and debug information. **Usually the one we need.** |
| **Upload /debug/elementum (with elementum.log) to pastebin** | Elementum's own log and debug information. Since 0.1.125. |
| **Upload /debug/all (no kodi.log) to pastebin** | Only debug information, **no log**. Send it only when asked. |

Elementum shows the link when it is done.

### Upload it from the TV app

With Elementum 0.1.125 and the TV app **0.6.0** or newer: _Settings → Upload the log_, then _Elementum_ or _Kodi_. The link is shown on the TV.
With an older app, open the Web UI on a phone or a computer: it is the same Elementum and the same log.

### Take the file yourself

Do this when Elementum does not start, the upload fails, or Kodi crashed:

- **Kodi's log:** [find _kodi.log_](https://kodi.wiki/view/Log_file/Advanced#Location) (and _kodi.old.log_),
  or install Kodi's own [log uploader add-on](https://kodi.wiki/view/Log_file/Easy) and run it.
- **Elementum's log:** _elementum.log_, see [where it is](#where-elementums-log-is).
- **From a browser**, while Elementum runs: open `http://<elementum address>:65220/debug/bundle` or `/debug/elementum`. It downloads the complete log, not only its end.

Attach the file to the issue: drag it into the text field on GitHub. Don't paste a long log as text.

## Before you share it

An uploaded log is **public**: anyone with the link can read it.

- It can have names of torrents, file paths, network addresses, and tracker addresses, which on private trackers can include your passkey.
- Since 0.1.125, API keys, tokens and passwords Elementum recognizes are hidden in **uploaded** logs.
  In a file you take yourself or download from `/debug/...` they may not be. Look through it first.
- Logs from versions before 0.1.124 can contain Elementum's own login and password. If you shared one, change the password.

When you are done, set _Log level_ back to _Info_ and turn off Kodi's debug logging.

## Where Elementum's log is

| Elementum runs | Folder of _elementum.log_ |
|---|---|
| In Kodi | _elementum_logs_ in Kodi's temporary folder (`special://temp`). |
| On its own | _logs_ in Elementum's profile (`-profilePath`, or the folder of the settings file). |
| In [Docker]({{% relref "/integrations/servers.md#docker" %}}) | _elementum_addon_data/logs_ in the data folder (`ELEMENTUM_DATA`). `docker compose logs` shows it too. |

_Log files path_, next to _Log level_, chooses another folder. The `-logPath` option sets the whole path of the file,
and then nothing goes to the console or to Kodi's log.
At 10 MB Elementum starts a new file. It keeps the last two, or five with `-logPath`.

## Debug pages

The upload buttons send these pages, which you can also open in a browser at `http://<elementum address>:65220`:

| Page | What is in it |
|---|---|
| `/debug/bundle` | Debug information and Kodi's log. Without Kodi it has Elementum's log instead, and with `-logPath` both. |
| `/debug/elementum` | Debug information and Elementum's own log. Since 0.1.125. |
| `/debug/all` | Only debug information: the torrent engine, timings and the state of the process. |

_Elementum → Status_ in Kodi shows their addresses:

![Elementum Status](/screenshots/log1.png)

![Status output](/screenshots/log2.png)
