# Agent sandbox

_An attempt at a setup for running coding agents where you don't want them to
have access to your entire computer, without having to trust the harness
itself._

These are the problems that this sandbox attempts to solve:

- Agents should not have the capability to access files outside of the directory
  where they were started.
- Agents should not be able to run in sensitive directories, such as your home
  directory, `~/.ssh` or system directories.
- Agents should not be able to change their own instructions.
- Agents should not be able to push code with your credentials.
- Agents should not share information across projects.
- Network egress should optionally be able to be limited.

Briefly, this sandbox is built using Docker, which isolates the agents from the
rest of the host. Two agents are supported: [Claude
Code](https://github.com/anthropics/claude-code), and
[OpenCode](https://opencode.ai) with a local model. The [Reference](#reference)
has a diagram of how it all fits together.

These are not the only potential issues with agents, and the sandbox only covers
some of them. In particular:

- In the default mode, agents can reach anything on the internet, your local
  network and services on your computer.
- Claude Code _always_ sends data to Anthropic, even in the `closed` mode.
- Agents can change files in your project that you then run outside the sandbox;
  carefully review all changes before you run anything.
- The sandbox is a container, so a kernel vulnerability could let an agent
  escape it.

## Requirements

- Docker Engine 25 and Docker Compose 2.33 or later.
- For OpenCode: a model server with an OpenAI-compatible API, on port 8080 of
  the host or on a remote host (see [OpenCode with a local
  model](#opencode-with-a-local-model)).

## Installation

Clone this repository and link the [`agent-sandbox`](./agent-sandbox) script
into a directory on your `PATH`, _e.g._:

```bash
ln -s /path/to/this/repo/agent-sandbox ~/.local/bin/agent-sandbox
```

Claude Code also needs a long-lived login token, which you create once with
`claude setup-token`; you can use the sandbox to create a token using the
`--shell` mode:

```bash
agent-sandbox --shell claude claude setup-token
```

Follow the link to log in, then save the token it prints in
`~/.local/share/agent-sandbox/claude-oauth-token` and make it readable only by
you (`chmod 600`).

## Usage

Run an agent (`claude` or `opencode`) from the project directory you want it to
work on:

```bash
cd /path/to/your/project
agent-sandbox [sandbox options] <agent> [agent options]
```

The first time you run an agent it will begin with building the Docker image, so
it will take longer that first time. The sandbox refuses to run in sensitive
directories such as your home directory, `~/.ssh` or system directories (see
[Blocked directories](#blocked-directories)). These are all of the sandbox
options:

| Option            | Default | Description                                             |
| ----------------- | ------- | ------------------------------------------------------- |
| `--arch <arch>`   | Host's  | Image architecture                                      |
| `--memory <size>` | `4g`    | Memory limit                                            |
| `--cpus <n>`      | `2`     | CPU limit                                               |
| `--pids <n>`      | `512`   | Process and thread limit                                |
| `--closed`        |         | Limit network egress                                    |
| `--shell`         |         | Start a shell in the container without running an agent |
| `--cleanup`       |         | Remove leftover containers/services without an agent    |
| `-h, --help`      |         | Show the help                                           |

The `--closed` mode with OpenCode means no internet access whatsoever, while
with Claude Code it means allowing connections to Anthropic _only_ (which is a
requirement for it to work at all).

## Configuration

Personal configuration goes in `~/.config/agent-sandbox/`. All files are
optional:

| File           | Effect                                      |
| -------------- | ------------------------------------------- |
| `blocked-dirs` | Adds to [`blocked-dirs`](./blocked-dirs)    |
| `AGENTS.md`    | Instructions for all agents                 |
| `<agent>/`     | Config files and directories for that agent |

Each file or directory in `claude/` or `opencode/` replaces the one with the
same name in the agent's config directory (`~/.claude/` or
`~/.config/opencode/`), _e.g._ `claude/settings.json` or `claude/skills/`,
except for the agent's instructions file (see [Agent
instructions](#agent-instructions)). They are mounted read-only, so settings
changed from within the agent that are stored in them aren't saved; edit them
here instead. Don't add directories that the agent writes its own data to, such
as Claude Code's `projects/` or `plugins/`.

For an example configuration, see
[here](https://github.com/fasterius/dotfiles/tree/main/agent-sandbox).

### Blocked directories

The sandbox refuses to run in any directory listed in
[`blocked-dirs`](./blocked-dirs) or in your own
`~/.config/agent-sandbox/blocked-dirs`. A plain entry blocks only that exact
directory, while an entry ending in `/**` also blocks everything below it.
Symlinks are resolved before matching and matching is case-insensitive.

### Agent instructions

On each start, the sandbox generates the agent's instructions file and mounts it
read-only into the container. It combines, in order:

1. `~/.config/agent-sandbox/AGENTS.md`: instructions for all agents.
2. `~/.config/agent-sandbox/<agent>/CLAUDE.md` or `AGENTS.md`: instructions for
   that agent only.
3. [`instructions/sandbox.md`](./instructions/sandbox.md): a description of the
   sandbox, with the container's architecture filled in.
4. In the `closed` mode,
   [`instructions/egress-closed.md`](./instructions/egress-closed.md): the
   network restrictions; for OpenCode in the `open` mode,
   [`instructions/web-search.md`](./instructions/web-search.md): how to use web
   search.

The generated files are kept in the project's directory inside
`~/.local/share/agent-sandbox/projects/`. These instructions only cover what
would be _e.g._ `~/.claude/CLAUDE.md` in your home directory, were you running
Claude without the sandbox; you can still use _e.g._ `CLAUDE.md` or `AGENTS.md`
inside your project repository like normal.

## About

This repository was written with the help of LLMs. The design decisions are
mine, and I have reviewed and tested all changes on my own machines.

## Reference

The rest of this README describes how the sandbox works in more detail, covering
the following sections:

- [Agents](#agents)
- [Isolation](#isolation)
- [Egress modes](#egress-modes)
- [Git](#git)
- [Maintenance](#maintenance)

This diagram shows how the parts fit together: what the agent can see of your
computer, and how it reaches its model and the internet in each mode.

```mermaid
flowchart TB
    subgraph host["Your computer"]
        project["Project directory"]
        home["Sandbox home<br/>(one per project and agent)"]
        config["Config, instructions,<br/>git settings and hooks"]
        llama["llama-server"]
        subgraph docker["Containers"]
            agent["Agent<br/>(Claude Code or OpenCode)"]
            proxy["Proxy<br/>(Claude Code, closed mode)"]
            fwd["Forwarder<br/>(OpenCode, both modes)"]
            search["Web search<br/>(OpenCode, open mode)"]
        end
    end
    anthropic["Anthropic API"]
    internet["The internet"]
    project -- read-write --> agent
    home -- read-write --> agent
    config -- read-only --> agent
    agent --> proxy ---> anthropic
    agent --> fwd --> llama
    agent --> search ---> internet
    agent -. open mode .-> internet
```

### Agents

#### Claude Code

Claude Code logs in with a long-lived token (see [Installation](#installation)),
shared by all projects and modes. The token is passed to Claude Code in the
environment, so the agent can read it, as it needs it to reach the model.

Such a token only gives access to the model, so Claude Code in the sandbox has
no access to the features of your claude.ai account: connectors, artifacts,
Claude in Chrome, and cloud and remote sessions. These would otherwise connect
all projects through your account and bypass the egress modes.

#### OpenCode with a local model

OpenCode runs against a model server that runs natively on the host, and is
reached through the forwarder. Any server with an OpenAI-compatible API
listening on port 8080 of the host works, such as `llama.cpp`, which is used as
the default provider here. The connection is set up in
[`opencode/opencode.jsonc`](./opencode/opencode.jsonc), which is mounted as
OpenCode's system config at `/etc/opencode/`: it defines the provider `llamacpp`
at `http://llm.internal:8080/v1` and disables session sharing.

To use a model server on another host instead, _e.g._ one on your Tailscale
network, set `SANDBOX_LLM_URL` to its address, such as
`https://llm.example.ts.net` (`http://` or `https://`, an optional port and no
path), in the environment or in `~/.local/share/agent-sandbox/env` (in Bash
syntax, _e.g._ `SANDBOX_LLM_URL=https://llm.example.ts.net`). That file is
machine-specific and kept outside the config directory, which may be under
version control. The forwarder then connects to that address instead of the
host's port 8080. The host name is resolved on the host, so that names that only
the host's resolver knows (_e.g._ Tailscale's) work, and for `https` the
certificate is checked against the name. The agent still only talks to the
forwarder, so the `closed` mode works the same. The address is IPv4 only, and
the API key (see below) must be the one that the remote server expects.

If the model server requires an API key, keep it in a file on the host, by
default `~/.local/share/llama.cpp/api-key`, or set `SANDBOX_LLM_API_KEY_FILE` to
the file's path. The file is mounted read-only at `/run/secrets/llm-api-key`,
and the system config sends its content as the key with `"apiKey":
"{file:/run/secrets/llm-api-key}"`; if there's no file, the key is empty. The
agent can read the key, as it needs it to reach the model.

The models must be listed in your own config,
`~/.config/agent-sandbox/opencode/opencode.json` (see
[Configuration](#configuration)); without it, OpenCode has no models to choose
from. Model names must match those served by the model server, _i.e._ the
section names in the `llama.cpp` presets file; For an example configuration, see
[this example](https://github.com/fasterius/dotfiles/tree/main/agent-sandbox).

To use the same theme in all projects, set it in a per-user `tui.json` (_e.g._
`"theme": "solarized"`); a theme chosen with `/theme` is only stored in that
project's home directory.

#### SearXNG web search

In the `open` mode, OpenCode searches the web through the project's own
[SearXNG](https://docs.searxng.org) instance, a metasearch engine that passes
each search on to a set of search engines and merges their results, without an
account or API key. Two supporting services provide it: `searxng`, the only one
of them with internet access, and `searxng-mcp`, an MCP server
([`mcp-searxng`](https://github.com/ihor-sokoliuk/mcp-searxng)) that can only
reach SearXNG and gives OpenCode a single search tool,
`search_searxng_web_search`. OpenCode connects to it with
[`opencode/opencode-egress-open.jsonc`](./opencode/opencode-egress-open.jsonc),
which is loaded with `OPENCODE_CONFIG`, and the agent's instructions explain how
to use it (see [`instructions/web-search.md`](./instructions/web-search.md)).
Both services run wherever the sandbox runs, also when the model server is on
another host. In the `closed` mode they aren't started, so there's no web search
at all.

The search engines are set in [`searxng/settings.yml`](./searxng/settings.yml).
A search without a shortcut only goes to the general engines (DuckDuckGo and
Brave). The science engines (PubMed, Europe PMC, arXiv, Semantic Scholar and
Crossref) and the IT engines (Anaconda.org, PyPI, Stack Overflow and ManKier)
only get the queries that ask for them with a shortcut, such as `!science`,
`!it` or `!pub`, and GitHub and Docker Hub are only searched with theirs (`!gh`
and `!dh`). Wikipedia isn't included, as SearXNG would have to send it contact
details with every search; the general engines should find its articles anyway.

SearXNG sends no cookies and runs no scripts, so a search engine only sees each
query, the time and the IP address of the computer that runs the sandbox.
OpenCode's built-in `websearch` tool, which uses commercial search APIs that
link queries to an account, is disabled in the system config.

The MCP server is pinned to a version in
[`compose/opencode-egress-open.yml`](./compose/opencode-egress-open.yml), as
it's a third-party project that changes often; to update it, check its changelog
and change the version of its `image` there.

### Isolation

All containers run with all Linux capabilities dropped (`cap_drop: ALL`),
`no-new-privileges` and Docker's default _seccomp_ profile (`seccomp:builtin`),
which blocks system calls that containers don't need, such as creating user
namespaces. The agent containers also have memory, CPU and PID limits (see
[Options](#options)).

The agent only sees two directories of the host:

- Your project directory (the current directory when you run `agent-sandbox`) is
  mounted at the same path inside the container, which the agent starts in —
  this is what the agent can read and edit. Claude Code keeps its session
  history and memory per project path, so each project gets its own.
- A home directory on the host, outside this repository, is mounted as the
  container's `$HOME` (`/home/dev`). This is where the agent persists its config
  and session history _between runs of the sandbox_. Each project has its own
  for each agent in `~/.local/share/agent-sandbox/projects/<id>/<agent>`, where
  `<id>` is the project directory's name followed by a checksum of its path
  (_e.g._ `~/.local/share/agent-sandbox/projects/my-project-1234567890/claude`).

Agents in different projects therefore share no writable files: one project's
agent can't read another's session history, and nothing it leaves in its home
directory, such as a skill, plugin or shell setting, reaches other projects.
Each project also gets its own Compose project, with its own networks and
supporting services (the proxy for Claude Code, and the forwarder to the model
server and, in the `open` mode, the search services for OpenCode), so agents in
different projects can't reach each other over the network either. What's still
shared is read-only: the images, your per-user configuration and the agent
instructions, plus the model server for OpenCode.

A project's data is kept together in its directory in
`~/.local/share/agent-sandbox/projects/`, along with the project's path and the
generated files the sandbox mounts. Moving or renaming a project gives it a new
directory there; move its data along by renaming the old one to the new ID.

### Egress modes

#### Open

The default `open` mode runs the agent with no egress limits. The other
hardening (see [Isolation](#isolation)) still applies; only the network
restriction is lifted. For OpenCode, the model server is still reached through
the forwarder, and web search goes through the project's own SearXNG instance
(see [OpenCode's web search](#opencodes-web-search)).

#### Closed

In the `closed` mode the agent can only reach its model, and nothing else:

```bash
agent-sandbox --closed opencode
```

The agent container has no direct route to the internet. Claude Code can only
reach a proxy (tinyproxy), which only allows the hosts in
[`proxy/model-claude`](./proxy/model-claude). OpenCode can only reach the
forwarder to the model server, so its language server downloads are disabled in
this mode, and the search services aren't started, so there's no web search
either. Its model catalogue (from models.dev) is disabled in both modes, as the
models are defined in your own config.

### Git

The project's `.git/config` (plus `.git/config.worktree`, if present),
`.git/hooks/` and submodules under `.git/modules/` are mounted read-only into
the container, so that an agent can't use them to run commands outside the
sandbox, as is a hooks directory inside the project that the repository uses
instead (`core.hooksPath`, _e.g._ `.husky/`). Agents can still stage, commit,
branch, merge and so on, but can't change the repository's settings with _e.g._
`git config` or `git remote add`.

This only applies to a repository at the top of the project that exists when the
sandbox starts. Repositories that the agent creates during a session and other
repositories inside the project aren't protected. In a project whose `.git` is a
file, such as a linked worktree, the repository isn't protected either, and git
doesn't work in the container, as the repository itself is outside of the
project. Other files in the project remain writable as well, so carefully review
any changes the agent has made with _e.g._ `git diff` before you run anything
from the project outside the sandbox.

Agents can't push with your credentials, as the container has none for remotes:
your SSH keys, Git credentials and tokens stay outside the sandbox, as neither
your home directory nor `~/.ssh` is mounted. No setting blocks pushing as such,
so in the `open` mode an agent could push with credentials it finds in the
project, _e.g._ a token in a `.env` file or in a remote's URL, or with
credentials given to it through a prompt injection, _e.g._ to someone else's
repository. Keep credentials out of projects you run agents in. In the `closed`
mode, pushing also fails at the proxy, as it only allows the model's hosts.

### Maintenance

#### Architecture

The agent image is built and run for the host's architecture by default: `arm64`
on _e.g._ Apple Silicon and `amd64` on _e.g._ Intel and AMD processors. It can
instead be built and run for the other architecture, which runs under emulation:

```bash
agent-sandbox --arch amd64 claude
```

Each architecture has its own image, so switching does not overwrite the other.

#### Updating the images

The agent's image is built from the included [`Dockerfile`](./Dockerfile) the
first time it is run, and is not updated after that. To update the agents and
the packages in the image, rebuild it from this repository with the latest base
images; `--no-cache` is needed as the agents' packages aren't pinned, so a
cached build would keep their old versions:

```bash
cd /path/to/this/repo
docker build --pull --no-cache --platform linux/arm64 --build-arg UID="$(id -u)" --build-arg GID="$(id -g)" --target claude -t claude-sandbox:arm64 .
docker build --pull --no-cache --platform linux/arm64 --build-arg UID="$(id -u)" --build-arg GID="$(id -g)" --target opencode -t opencode-sandbox:arm64 .
```

For the `amd64` image, replace both `arm64` with `amd64`. The image names must
match the `image` of the agent in `compose/<agent>.yml`, or the new image isn't
used. The build arguments give the image's user your user and group IDs, which
it needs on Linux to write to your project and its home directory. Also pull the
latest images of the supporting services, the proxy for Claude Code, and the
forwarder to the model server and SearXNG for OpenCode:

```bash
docker pull kalaksi/tinyproxy:latest
docker pull alpine/socat:latest
docker pull searxng/searxng:latest
```

Pull SearXNG regularly, as its updates fix search engines whose pages have
changed. The MCP server for OpenCode's web search is pinned to a version instead
(see [OpenCode's web search](#opencodes-web-search)).

Running containers of the supporting services are recreated with the new images
the next time an agent starts.

#### Cleaning up

When the last session of a project exits, also when its terminal is closed, the
sandbox removes the project's supporting services and networks. If a session
doesn't get to do so, _e.g._ because Docker or the computer was restarted,
remove them with:

```bash
agent-sandbox --cleanup
```

This removes the containers and networks of all projects without a running
agent, and lists the data directories of projects whose directory no longer
exists, for you to delete if you don't need them.
