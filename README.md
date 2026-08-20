# TALK for Debian and Ubuntu

Published `.deb` packages. **No source lives here** — this repo is a publishing
target, exactly like `talk-studio-release` is for macOS. The build code is in
`talk-studio/scripts/build-deb.sh`.

## Install

```sh
sudo apt install ./talkersoft-talk_<version>_<arch>.deb
talkctl login
```

`talkctl login` asks for a machine token from the web console, verifies it
against the hub, stores it, enables linger so the daemon survives logout, and
starts the service. Two commands, because the token is the one thing no package
can invent.

## What it installs

| path | what |
|---|---|
| `/usr/bin/talkctl` | `login` · `status` · `logout` |
| `/usr/lib/talk/daemon/bin/talk-daemon` | the daemon |
| `/usr/lib/talk/vendor/wezterm/bin/` | vendored wezterm (not in the Ubuntu archive) |
| `/usr/lib/talk/mcp/server.js` | the internal MCP server |
| `/usr/lib/systemd/user/talk-daemon.service` | installed, **not** enabled |

## Prerequisites, deliberately not dependencies

**Node** and **an agent CLI** are yours. The daemon resolves them from *your*
shell, so whichever versions you already use are the ones agents get. Making
them package dependencies would encode what an MCP server is written in and
which agent exists — neither is ours to decide.

If they are missing, a launch fails and says so. That is the right outcome for
people who live in a terminal: a PATH you control is yours to fix.

## Why the package is not called `talk`

Debian already ships `talk` — the BSD chat client — and it owns `/usr/bin/talk`.
Ours is `talkersoft-talk`, and its binary is `talkctl`.

## Why it runs as you

The daemon is a **systemd user service**, not a system one. An agent *is* you on
that machine: your shell, your `$HOME`, your keys. `talkctl login` enables
`linger` so it still runs at boot with nobody logged in — the one flag that
decouples a user service from your SSH sessions.
