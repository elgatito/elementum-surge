+++
title = "AI assistants (MCP)"
description = "Let an AI assistant find movies and shows, and manage torrents and your library"
weight = 6
+++

Since 0.1.126 Elementum is also an [MCP](https://modelcontextprotocol.io) (Model Context Protocol) server, so an AI assistant such as Claude can use it for you.
Then you ask in plain words:

- _Find a well rated French thriller from the 90s and download it in 1080p._
- _Which shows of my library have I not finished?_
- _Pause everything except what is almost done._

There is nothing to turn on. The server is at `http://<elementum address>:65220/mcp` (Streamable HTTP), on the same port and with the same [login]({{% relref "_index.md#logging-in" %}}) as the rest.

## Connect an assistant

**Claude Code:**

```sh
claude mcp add --transport http elementum http://127.0.0.1:65220/mcp

# with a login
claude mcp add --transport http elementum http://127.0.0.1:65220/mcp \
  --header "Authorization: Basic $(printf '%s' 'login:password' | base64)"
```

**Other assistants** usually take an entry like this one in their settings. `headers` is only needed with a login: its value is `Basic` and the base64 of `login:password`.

```json
{
  "mcpServers": {
    "elementum": {
      "type": "http",
      "url": "http://127.0.0.1:65220/mcp",
      "headers": { "Authorization": "Basic bG9naW46cGFzc3dvcmQ=" }
    }
  }
}
```

Use the address of the device with Elementum instead of `127.0.0.1` when it is another one. The assistant has to run in your network to reach it.

## What it can do

| Area | Tools |
|---|---|
| Find movies and shows | `search_titles`, `discover_titles` (by genre, year, country, language, cast), `list_titles` (popular, trending, top rated and more), `list_genres`, `get_title`, `get_season`, `search_people`, `get_person_credits` |
| Library and watched | `list_library`, `add_to_library`, `remove_from_library`, `set_watched` |
| Your tracker (Trakt, Simkl, MDBList, Scrob) | `list_tracker` and `set_tracker_listed` (watchlist and collection), `list_next_up` |
| Torrents | `search_torrents`, `add_torrent`, `list_torrents`, `control_torrent` (pause, resume, check the data), `list_torrent_files`, `set_torrent_files`, `assign_torrent`, `remove_torrent` |

It **cannot** start a playback, change settings or providers, or link an account.

Torrents it adds are stored in the download folder, so one has to be set in Elementum's settings. Searching uses the [search you have chosen]({{% relref "/burst/_index.md#which-search-is-used" %}}).

## Security

- Without a login, everyone who can reach the port can use `/mcp`, as with the [JSON API]({{% relref "json-api.md" %}}). [Set one]({{% relref "_index.md#logging-in" %}}).
- Whether the assistant asks you before it does something depends on the assistant. `remove_torrent` can delete downloaded files: let it ask for that one.
- Links of torrents, which can contain your passkey of a private tracker, are not sent to the assistant. Names of torrents, your library and your lists are.
- Web pages of other sites cannot use `/mcp` through your browser.

## Troubleshooting

- **401:** the login is missing or wrong, see `headers` above.
- **403 behind a reverse proxy** on the same machine: set a login. Without one Elementum refuses such requests.
- **404:** Elementum is older than 0.1.126, [update it]({{% relref "/getting-started/updating.md" %}}).
- **"the download folder is not set"** when adding a torrent: choose a folder in _General → Storage_.
