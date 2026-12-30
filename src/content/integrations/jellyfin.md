+++
title = "Jellyfin"
description = "Elementum's library in Jellyfin, with playback and watched state"
weight = 5
+++

Since 0.1.121 Elementum can keep a copy of its library for [Jellyfin](https://jellyfin.org/). Movies and shows you add to Elementum's library appear
in Jellyfin, play through Elementum, and their watched state is synced both ways.

The copy is a folder with small `.strm` files, each with a link to Elementum, and `.nfo` files. No video is stored in it.

## Set it up

1. In _Elementum → Configure → General_, section _Jellyfin_ (in the [Web UI]({{% relref "web-ui.md" %}}): _Settings → Elementum settings → General_):

   | Setting | Value |
   |---|---|
   | Jellyfin library folder | An empty folder that Jellyfin can read. It must not be Elementum's library folder, or be inside it or around it. Empty turns the copy off. |
   | Elementum address for Jellyfin | Leave empty to use Elementum's address in your network. Otherwise the address that Jellyfin and its apps can reach, like `http://192.168.1.10:65220`. |
   | Jellyfin server address | For example `http://192.168.1.10:8096`. |
   | Jellyfin API key | Create one in Jellyfin's _Dashboard → API Keys_. |
   | Jellyfin user | Whose watched state is synced. Empty: the first administrator. |

2. In Jellyfin, add two libraries: _Movies_ with the folder `Movies`, and _Shows_ with the folder `Shows`, both inside the folder you chose.

> [!NOTE]
> With Jellyfin in a container, mount the folder at **the same path** Elementum uses. Elementum tells Jellyfin which paths changed,
> and with other paths new items appear only after Jellyfin's own library scan.

## How it works

- **Changes** in Elementum's library are copied after about 10 seconds. With the server address and the API key, Jellyfin is told what changed.
- **Playing** an item searches for it like Elementum's automatic choice, takes the first result and starts when it is buffered.
  You don't choose a stream, so set up the [search]({{% relref "/burst/_index.md" %}}) and the _Stream sorting_ in Elementum's _Providers_ settings first.
- **Watched state** is synced every 5 minutes. It needs the server address and the API key.
- **Notifications** of Elementum, such as a failed playback, appear in the Jellyfin apps of that user.
- The links in the `.strm` files need no login. Each is signed and plays only its own item: don't share the folder.
