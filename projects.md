---
layout: page
title: Projects
permalink: /projects/
---

Public work of my own, grouped by the problem it solves. The common thread is
getting old systems and new tooling to talk to each other.

## Tools

### [Docker Stack Edit for Unraid](https://github.com/Carltk/unraid-stack-edit)
*In Unraid's Community Applications library.*

Unraid's own Docker Edit button only works for template containers. If you run your apps
as Docker Compose stacks, changing one means a shell or the janky bottom of page
compose section. Stack Edit adds **Edit Stack** to the container menu on the Docker tab and the Dashboard, for every compose
container, and opens every file that stack uses in a tabbed editor: compose files
and overrides, the `.env`, each service's `env_file` and Dockerfile. It refuses to
save a stack that `docker compose config` rejects or a file that changed on disk
since you opened it, keeps the last 20 versions of each file, and applies the change
with live output. PHP, MIT licensed.

### [SessionLights](https://github.com/Carltk/sessionlights)
One coloured light per Claude Code session, always in view, so you can see which
session is busy, idle or waiting on you without cycling through terminal tabs.
An always-on-top strip with a clock and system stats on Windows, a top-panel bar
on Linux. Ships as a Claude Code plugin, written in Go.

### [BranchBar](https://github.com/Carltk/branchbar)
A small chip in the top bar that drops down a lane graph of a git repo: branches,
worktrees, what is and isn't pushed, and open pull requests with their CI and
review state. Read-only, redraws within half a second of any ref moving. Go, on
Windows and Linux.

### [Linux_bin_utils](https://github.com/Carltk/Linux_bin_utils)
Shell utilities I use across my own machines.

## Hardware

### [luckfox-ui](https://github.com/Carltk/luckfox-ui)
A config-driven touchscreen dashboard for the [Luckfox Pico](https://www.luckfox.com/EN-Luckfox-Pico-Ultra?ci=506) (Rockchip RV1106G3,
ARM Cortex-A7), written in pure Go with CGO disabled and no module dependencies
beyond the standard library. It talks to the Linux framebuffer and evdev
touchscreen directly through raw ioctls, polls a JSON API, and renders typed
widgets onto pages you can define in a config file.

## Legacy meets AI

### [mcp-accessdb-go](https://github.com/Carltk/mcp-accessdb-go)
MCP server in Go providing AI assistant access to legacy Access97 databases.
Bridges 30-year-old data infrastructure with modern LLM tooling.

### [mcp-server-access-mdb-with-access97](https://github.com/Carltk/mcp-server-access-mdb-with-access97)
Python MCP server supporting both modern Access/SQLite and legacy Access97 formats.

{% include external-links.html %}
