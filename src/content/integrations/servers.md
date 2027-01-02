+++
title = "Docker and servers"
description = "Run Elementum in Docker, also behind a VPN, as a Linux daemon or a Windows service, for Kodi or on its own"
weight = 4
+++

Elementum does not need to run on the Kodi device. It can run on a NAS, a server or in Docker, and serve Kodi
devices, the [TV app]({{% relref "tv-app.md" %}}), the [Android app]({{% relref "android-app.md" %}}) and other [apps]({{% relref "json-api.md" %}}) from there.

## Docker

The image `ghcr.io/elementumorg/elementum` has everything Elementum needs, for `amd64`, `arm64` and `arm/v7`. It is rebuilt for every release.
It comes from the [elementum-docker](https://github.com/ElementumOrg/elementum-docker) repository, which also has ready files for Docker Compose and [all options](https://github.com/ElementumOrg/elementum-docker#customize).

There are two ways to use it:

| | On its own | Server for Kodi |
|---|---|---|
| You use | The [Web UI]({{% relref "web-ui.md" %}}), the [TV app]({{% relref "tv-app.md" %}}), the [Android app]({{% relref "android-app.md" %}}) | Kodi, and all of these too |
| In `.env` | Nothing needed | `REMOTE_IP` |
| Settings are in | `settings.json` in the data folder | The add-on in Kodi |
| You change them in | The Web UI | Kodi or the Web UI |
| Kodi must run | No | When the container starts, and when Elementum saves a setting |

In both, Elementum in Docker does all the work: it searches, downloads, streams, keeps the library and talks to Trakt and the like. The add-on in Kodi only shows menus and plays.

### Start

You need [Docker](https://docs.docker.com/engine/install/) with [Compose](https://docs.docker.com/compose/install/) 2.17 or newer.

```sh
git clone https://github.com/ElementumOrg/elementum-docker.git
cd elementum-docker
cp example.env .env
mkdir -p data downloads
docker compose up -d
```

All settings of the container are in `.env`. After a change, run `docker compose up -d` again. On Windows and macOS choose another [network](#networks) first.

### On its own, without Kodi

This is how it starts when you change nothing. Use it in the [Web UI]({{% relref "web-ui.md" %}}), the [TV app]({{% relref "tv-app.md" %}}), the [Android app]({{% relref "android-app.md" %}}) or other apps.

1. Set `ELEMENTUM_LOGIN` and `ELEMENTUM_PASSWORD` in `.env`. Without them everyone in your network can change and delete everything, see [Security]({{% relref "_index.md#security" %}}).
2. Open `http://<docker host>:65220/web/` and choose where to search, in _Settings → Built-in search settings_ ([Built-in search]({{% relref "/burst/builtin.md" %}})).
3. Torrents are kept in memory at first. To save them in the `downloads` folder, set _Settings → Elementum settings → Download storage type_ to _Use files_.

The settings are in `settings.json` in the data folder, see [Settings file]({{% relref "/configuration/elementum/command-line.md#settings-file" %}}).

### As a server for Kodi

In this example Kodi is at `192.168.0.10`, and the computer with Docker at `192.168.0.40`.

1. In Kodi, set up Elementum as you like, and allow remote control (_Settings → Services → Control_, both _Application control_ options).
2. In `.env`, set `REMOTE_IP=192.168.0.10`, and `DISABLE_LIBRARY_SYNC=true` unless you set up the [library](#library). Run `docker compose up -d`.
3. In Kodi, in _Elementum → Configure → Addon Startup_, turn on _Do not start binary (client mode)_ and set _Remote host_ to `192.168.0.40`.
   If `.env` has a login, enter it in _Remote host login_ and _Remote host password_.
4. Restart Kodi.

You do not copy or export any settings: Elementum reads them from this Kodi, and you go on changing them there, or in the Web UI.

**Ports.** Elementum and Kodi connect to each other, so there are two. Each side calls its own one "local". Leave them as they are, unless something else uses them:

| Port | Who listens | Who connects | In Kodi | In `.env` |
|---|---|---|---|---|
| `65220` | Elementum, `192.168.0.40` | Kodi | _Remote port_ | `LOCAL_PORT` |
| `65221` | Kodi, `192.168.0.10` | Elementum | _Local port_ | `REMOTE_PORT` |

**Search.** Elementum searches by itself, with the [built-in search]({{% relref "/burst/builtin.md" %}}). Its settings are in the Web UI, `http://192.168.0.40:65220/web/`, in _Settings → Built-in search settings_. You do not need Burst in Kodi.

**If Kodi is often off.** Elementum saves new settings in Kodi, also the Trakt login, which changes about every day. When Kodi is off at that moment, you may have to log in again.
To keep the settings in a [file]({{% relref "/configuration/elementum/command-line.md#settings-file" %}}) instead, add `ELEMENTUM_CONFIG_PATH=/home/ubuntu/elementum_data/settings.json` to `.env`.
It starts with default settings. From then on change them in the Web UI: those in Kodi's window are not used, except _Addon Startup_.

### Behind a VPN

With [Gluetun](https://github.com/qdm12/gluetun), a VPN client in a container of its own, Elementum reaches the internet only through the VPN, and not at all when the VPN is down.
The Web UI still opens from your network.

1. In `.env`, set `COMPOSE_FILE=docker-compose.yml:docker-compose.gluetun.yml` (on Windows `;` in place of `:`).
2. Copy `example.gluetun.env` to `gluetun.env`, and fill it in with what [Gluetun's page about your VPN](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers) lists.
3. Run `docker compose up -d`.
4. Run `docker compose exec gluetun wget -qO- https://ipinfo.io/ip`. It must not show your own address.

- **For Kodi** also set `FIREWALL_OUTBOUND_SUBNETS` in `gluetun.env` to your home network, like `192.168.0.0/24`, and `SERVER_EXTERNAL_IP` in `.env` to the address of the Docker host.
- **Incoming connections** need a VPN that forwards ports. `example.gluetun.env` shows how to set it up.
- Restart Gluetun with `docker compose restart gluetun`, not with `docker restart`: Elementum has to restart with it.

### Networks

| Docker on | In `.env` |
|---|---|
| Linux | Nothing: it uses the `host` network. Several Kodi devices can use one server. |
| Windows and macOS (Docker Desktop) | `COMPOSE_FILE=docker-compose.yml:docker-compose.bridge.yml` (on Windows `;` in place of `:`) |

With Docker Desktop and with Gluetun, Elementum does not see the real addresses. The Web UI and the apps work as they are.
For Kodi set `SERVER_EXTERNAL_IP` to the address of the Docker host; only one Kodi device can use the server then.

### Library

Skip this if you do not use Kodi's own library (_Movies_ and _TV shows_ in its main menu).

Elementum adds a movie to Kodi's library by writing a small `.strm` file. Elementum writes it and Kodi reads it, so both need the same folder. The easiest is the one Elementum has already:

1. Share `data/elementum_library` of the computer with Docker in your network (SMB or NFS).
2. In Kodi, add `Movies` and `Shows` from this share as video sources, as `smb://192.168.0.40/elementum_library/Movies/` and `…/Shows/`.
3. Kodi and Elementum now have different names for the same folder. Tell Elementum both in `.env`, as `name in Kodi|name in the container`:

    ```ini
    DISABLE_LIBRARY_SYNC=false
    LIBRARY_SUBSTITUTION1=smb://192.168.0.40/elementum_library|/home/ubuntu/elementum_data/elementum_library
    ```

4. Run `docker compose up -d`.

The name in Kodi is exactly what Kodi uses for its sources, without `Movies` at the end. For a network drive in Windows it is like `Z:\elementum_library`, for a mounted folder in Linux like `/storage/elementum_library`.

> [!NOTE]
> The names `smb://…`, `nfs://…` and `\\server\…` work in versions of Elementum after **0.1.126**. Until then use a network drive or a mounted folder.

The library can also be on the Kodi device or on a NAS, see the [repository](https://github.com/ElementumOrg/elementum-docker#library).

### On a NAS, in Portainer and elsewhere

The image needs no other files. Paste this as a stack or a project, and change the values:

```yaml
services:
  elementum:
    image: ghcr.io/elementumorg/elementum:latest
    network_mode: host
    user: "1000:1000" # owner of the folders below
    environment:
      TZ: Europe/London
      ELEMENTUM_LOGIN: user
      ELEMENTUM_PASSWORD: password
    volumes:
      - /path/to/data:/home/ubuntu/elementum_data
      - /path/to/downloads:/home/ubuntu/elementum_downloads
    restart: unless-stopped
```

The [repository](https://github.com/ElementumOrg/elementum-docker#use-it-somewhere-else) has the same with a VPN, and shows how to add a [graphics card](https://github.com/ElementumOrg/elementum-docker#graphics-card) for the [conversion of films]({{% relref "web-ui.md#films-your-device-cannot-play" %}}).
To move Elementum to another computer, run `docker compose down`, copy the data folder and the downloads there, and start it with them.

### What is where

Everything worth keeping is in two folders on your computer. The container has nothing of yours, so you can replace it at any time.

| Folder | What is in it |
|---|---|
| `data/elementum_addon_data/` | Database with the library and history, cache, their backups, `logs/`, and `providers/` with the settings and logins of the search |
| `data/elementum_torrents/` | Your torrents and their progress |
| `data/elementum_library/` | `Movies` and `Shows` for Kodi's library |
| `data/settings.json` | All settings and tokens, when Elementum runs on its own |
| `downloads/` | Downloaded files |

### Update

```sh
git pull
docker compose pull
docker compose up -d
```

This replaces only the container. Torrents, downloads, library, database, cache and settings stay, and Elementum converts older data by itself.

- **If you used the repository before January 2027**, follow [these steps](https://github.com/ElementumOrg/elementum-docker#from-the-repository-before-january-2027) once.
- **To stay on a version or go back to one**, set `ELEMENTUM_VERSION=0.1.126` in `.env`. An older version may not understand newer data, so copy the data folder before an update if you may want to go back.

### Move from Kodi to Docker

To go on with the torrents, library and history of an Elementum that runs in Kodi, close Kodi and copy its folders before the first start:

| In Kodi | In Docker |
|---|---|
| `userdata/addon_data/plugin.video.elementum/` | `data/elementum_addon_data/` |
| The folder in _Torrent files path_ | `data/elementum_torrents/` |
| The folder in _Library path_ | `data/elementum_library/` |
| The folder in _Download path_ | `downloads/` |

The paths are in _Elementum → Configure_. Those that begin with `special://temp` are in Kodi's temporary folder, and `userdata` is in [Kodi's data folder](https://kodi.wiki/view/Kodi_data_folder).
To run without Kodi, also move `data/elementum_addon_data/settings.json` to `data/settings.json` (Elementum 0.1.120 and later has this file). Its paths do not matter, the container uses its own.

### Troubleshooting

- **The log:** `docker compose logs elementum`, or `elementum_addon_data/logs/elementum.log` in the data folder. The Web UI can [upload it]({{% relref "/help/log.md#upload-it-from-the-web-ui" %}}) for a bug report.
- **`cannot write to /home/ubuntu/elementum_data`:** change the owner of the folders (`sudo chown -R 1000:1000 data downloads`), or set `PUID` and `PGID` in `.env` to their owner.
- **The container restarts all the time with `REMOTE_IP`:** it cannot get the settings from Kodi. Kodi must run, with the add-on and remote control on.
- **Kodi does not see new items in the library:** the first half of `LIBRARY_SUBSTITUTION1` must be what Kodi uses for its source. The log has a line `Using library substitutions` with both halves.
- **`lsd_error_alert: Local Service Discovery error`** in the log is harmless: Elementum cannot look for other torrent clients in the home network through one of its network interfaces.
- `docker compose exec elementum bash` opens a shell in the running container; `nc -vz <kodi address> 65221` checks that it reaches Kodi.

## Linux daemon and Windows service

Run the `elementum` binary from the add-on zip (`resources/bin/<platform>/`) with these options.
A systemd unit for a standalone Elementum:

```ini
[Unit]
Description=Elementum
After=network-online.target

[Service]
User=elementum
ExecStart=/opt/elementum/resources/bin/linux_x64/elementum \
    -addonPath=/opt/elementum/ \
    -configPath=/var/lib/elementum/settings.json \
    -profilePath=/var/lib/elementum/ \
    -downloadsPath=/srv/downloads/ \
    -logPath=/var/lib/elementum/elementum.log \
    -localLogin=user -localPassword=secret
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`-addonPath` points at the unpacked add-on zip: Elementum takes its translations, default settings and images from there. The Web UI is in the binary itself.
On Windows, a service manager such as NSSM can run `elementum.exe` with the same options.
All options are listed in [Command-line options]({{% relref "/configuration/elementum/command-line.md" %}}).
