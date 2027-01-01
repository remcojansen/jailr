# jailr

Run [OpenCode](https://opencode.ai/) or
[GitHub Copilot CLI](https://github.com/github/copilot-cli) inside a
container, smoothly. This project
provides a container image with both agent CLIs, common utilities, and asdf
for installing project-specific tools. The launcher mounts your project(s)
and forwards your preferred agent CLI flags. It also supports personal
agent instructions and integration with [Hunk](https://hunk.dev/)
(a host-side terminal diff reviewer).

## Features

- 🤖 **Model-independent** — run either OpenCode or GitHub Copilot CLI in the
  same container image; pick per run with `--agent` (default: `opencode`)
- 🛡️ **Contained execution** — the agent runs in a container with access to
  the directories and integrations you provide
- 🚫 **Limit filesystem writes** — mount projects read-only when they don't
  need to be modified
- ✅ **More confidence with broad permissions** — Container isolation can
  reduce the risks of granting the agent broad permissions. Writable mounts,
  network access and forwarded credentials remain accessible.
- 💾 **Persistent state** — agent config, permission approvals, and session
  history survive across runs using the same state volume
- 🔑 **Seamless auth & commit signing** — GitHub token, GPG/SSH agent all
  forwarded live from the host, nothing copied into the image or volume
- 🌉 **Host bridge** — a single-use, loopback-only SSH session connects the
  launcher to the container and forwards selected integrations
- 🧰 **Per-project language versions via asdf** — install the Node/Go/Python/etc.
  versions pinned in mounted projects' `.tool-versions` files on launch

The container has network access; forwarded tokens, agents and integrations
also grant capabilities beyond mounted files. Review the startup summary and
the agent's permission prompts before granting access.

## Prerequisites

- [Podman](https://podman.io/) (preferred) or [Docker](https://www.docker.com/)
- Authentication keys for your chosen agent:
  - **For GitHub Copilot and GitHub CLI**: A GitHub token available as `GH_TOKEN`
    or `GITHUB_TOKEN` in your shell environment, or `gh` installed and
    authenticated (`gh auth login`)
  - **For OpenCode**: Model provider API keys (OpenAI, Anthropic, Mistral, Google)
- (Optional) [Hunk](https://hunk.dev/) installed on the host if you want
  agent-driven diff review
- OpenSSH client for the launcher to shell into the container image.

### Authentication Setup

jailr forwards the following authentication environment variables to the
container. Set the appropriate variables in your shell before running jailr:

#### For GitHub Copilot and GitHub CLI

```bash
export GH_TOKEN="ghp_your_github_token_here"
# or
export GITHUB_TOKEN="github_pat_your_token_here"
```

#### For OpenCode model providers

```bash
# OpenAI
export OPENAI_API_KEY="sk-your-openai-api-key"

# Anthropic
export ANTHROPIC_API_KEY="sk-ant-your-anthropic-key"

# Mistral
export MISTRAL_API_KEY="your-mistral-api-key"

# Google
export GOOGLE_API_KEY="your-google-api-key"
```

#### Using GitHub CLI authentication

If you have `gh` installed and authenticated, jailr automatically detects and
forwards its token:

```bash
gh auth login
```

### User-level env file

For persistent local credentials, jailr can read defaults from:

```text
${XDG_CONFIG_HOME:-$HOME/.config}/jailr/.env
```

For example:

```dotenv
# Comments and blank lines are allowed
MISTRAL_API_KEY=your-mistral-key
export OPENAI_API_KEY="your-openai-key"
ANTHROPIC_API_KEY='your-anthropic-key'
```

Quotes are optional; variable and command expansion is not performed.
Duplicate keys and malformed lines are rejected with the filename and line
number. Only the authentication variables listed above are loaded.
Environment variables override file values for the same key, and `gh auth
token` remains the fallback. Set `JAILR_ENV_FILE` to use a different file.

```bash
chmod 600 ~/.config/jailr/.env
JAILR_ENV_FILE=~/.config/jailr/work.env jailr
```

## Quickstart

```sh
# Build the image and install the launcher (from the repo root)
make build                                   # or: make build ENGINE=docker
make install                                 # copies bin/jailr to /usr/local/bin

# Run it against the current directory (OpenCode, the default agent)
cd /path/to/your/project
jailr

# Or run Copilot CLI instead:
jailr --agent copilot -- --model claude-sonnet-5
```

Everything after `--` is forwarded verbatim to the selected agent's CLI
inside the container (model selection, permission/approval flags, etc.) —
no project-specific presets, just pass what you want each time.

`make install` copies the script (not a symlink) to `$(PREFIX)/bin`
(default `/usr/local/bin`; override with e.g. `make install
PREFIX=$HOME/.local`). `make uninstall` removes it. See `make help` for all
targets. Without `make`, you can also just add the `bin/` directory to your
`PATH` directly, or build/run the image manually with `podman build`/`docker
build`.

## What the launcher does

`bin/jailr`:

1. Detects your container engine — **Podman first, Docker as fallback** (see
   [Engine selection](#engine-selection) below).
1. Bind-mounts each `--mount`/`-m` or `--mount-ro` path into the container
   at the same absolute path as on the host (unless you give an explicit
   `host:container` mapping). The first mount of either kind is the
   primary project: the container's working directory, and the source
   for the default state volume name.
1. Creates/reuses a named volume mounted at the container user's home
   directory, so agent config, permission approvals, and session/history
   state persist across runs. Its name is derived from the first mount by
   default; `--state-volume` selects a name explicitly.
1. If `~/.gitconfig` exists on the host, bind-mounts it read-only into the
   container (see [Git configuration](#git-configuration) below).
1. If the selected agent's config file exists on the host
   (`~/.copilot/config.json` or `~/.config/opencode/opencode.json(c)`),
   seeds it into the container on the first run with a given state volume.
1. If the selected agent's instructions file exists on the host
   (`~/.copilot/copilot-instructions.md` or `~/.config/opencode/AGENTS.md`),
   bind-mounts it read-only into the container. Host `~/.agents/skills` is
   also mounted read-only when present (see
   [Copilot config and instructions](#copilot-config-and-instructions) /
   [OpenCode config and instructions](#opencode-config-and-instructions)
   below).
1. Passes `GH_TOKEN`/`GITHUB_TOKEN` from your host shell into the remote
   agent invocation for that run only (nothing is written to the image
   or the persistent volume). Falls back to `gh auth token` if `GH_TOKEN`
   is unset but `gh` is authenticated.
1. Forwards `TERM_PROGRAM`/`TERM_PROGRAM_VERSION` from your host shell so
   Copilot CLI's hyperlink support detection still recognizes terminals
   like Ghostty, iTerm2, WezTerm, or VS Code inside the SSH session —
   otherwise links render styled but aren't clickable.
1. Auto-detects host GPG/SSH agents and Hunk runtime state, enabling available
   integrations unless disabled with `--no-gpg-agent`, `--no-ssh-agent`, or
   `--no-hunk-agent`. Explicit `--gpg-agent`, `--ssh-agent`, and `--hunk-agent`
   flags instead require the corresponding host setup. Hunk's runtime state is
   mounted read-only and its loopback-only broker is forwarded over SSH.
1. Starts the container **detached**, then connects in over a
   narrowly-scoped, loopback-only SSH session (fresh single-use keypair,
   torn down with the container) to run the selected agent CLI (`copilot`
   or `opencode`, see [Agent selection](#agent-selection)) as the aligned
   runtime user, forwarding any args you passed after `--`. This SSH
   bridge is also what [agent forwarding](#agent-forwarding-gpg--ssh) and
   Hunk's broker ([Hunk integration](#hunk-integration)) piggyback on.

Before starting the container, the launcher prints the selected engine, image,
agent, working directory, state volume, project and additional mounts, and
enabled integrations and whether automatic tool installation is enabled. It
reports whether a GitHub token is available without printing the token or
forwarded agent arguments. The summary uses color on
supported terminals; set `NO_COLOR` to disable it.
When both input and the summary are connected to a terminal, press Enter
to continue or Ctrl-C to cancel. Non-interactive runs do not pause.

### Options

```text
jailr [-m <path> ...] [options] [-- <agent CLI args...>]

  -m, --mount <host_path>[:<container_path>]
                                 Bind-mount a directory read-write (repeatable).
  --mount-ro <host_path>[:<container_path>]
                                 Bind-mount a directory read-only (repeatable).
                                 Both default to the same container path as the
                                 host. The first mount is the primary project.
                                 With no mounts, the current directory is
                                 mounted read-write.
  -i, --image <name>            Container image to run (default: jailr)
  --agent <copilot|opencode>    Agent CLI to run in the container (default: opencode)
  --state-volume <name>         Named volume for persistent home state
                                 (default: derived from the first mount)
  -e, --engine <podman|docker>  Force a specific container engine
  -g, --gitconfig <path>        Host file to mount read-only as ~/.gitconfig
                                 (default: ~/.gitconfig)
  --gpg-agent                   Require and forward the host gpg-agent socket and mount
                                 public keyrings read-only (default: auto-detect)
  --no-gpg-agent                Disable GPG agent forwarding
  --ssh-agent                   Require and forward host SSH_AUTH_SOCK for SSH public-key
                                 auth and signing (default: auto-detect)
  --no-ssh-agent                Disable SSH agent forwarding
  --hunk-agent                  Require and enable agent access to host Hunk live sessions
                                 (default: auto-detect)
  --no-hunk-agent               Disable Hunk integration
  --auto-install-tools          Install pending .tool-versions tools via asdf without
                                 prompting (default)
  --no-auto-install-tools       Prompt before installing pending tools; non-interactive
                                 runs skip installation
  --debug                       Stream container logs and keep the container
                                 for inspection after exit or startup failure
  -h, --help                    Show help
```

Example with multiple mounted projects, custom gitconfig, GPG agent
forwarding and additional Copilot CLI flags:

```sh
jailr \
  -m /path/to/your/first-project \
  -m /path/to/your/second-project \
  --agent copilot \
  --gpg-agent \
  --gitconfig ~/.gitconfig-default \
  -- \
  --model claude-sonnet-5
```

`/path/to/your/first-project` is the primary project (container's working
directory, and the one used to name the persistent state volume unless
`--state-volume` is set).

### Agent selection

`--agent copilot` or `--agent opencode` (default: `opencode`, or
`JAILR_AGENT`) selects which CLI the launcher execs inside the
container once connected. Both are preinstalled in the same image, so
switching doesn't require a rebuild. Arguments after `--` go to whichever
CLI is selected — see [What the launcher does](#what-the-launcher-does)'s
config-seeding steps and the [Copilot](#copilot-config-and-instructions) /
[OpenCode](#opencode-config-and-instructions) config sections below for how
each agent's host config is picked up.

### Persistent state volumes

By default, the volume name is derived from the primary project's host path.
Use the same explicit volume name to retain state across different primary
projects:

```sh
jailr --state-volume my-workspace -m /path/to/first-project
jailr --state-volume my-workspace -m /path/to/second-project
```

Volume names must start with a letter or digit and contain only letters,
digits, underscores, periods, and hyphens. The volume is created if needed
and is not removed when the container exits. Only one container launched by
this version of the launcher can use a given state volume at a time, per
container engine. A retained or stopped container also reserves the volume;
inspect it and remove it when no longer needed. Containers started by older
launchers or outside the launcher are not covered by this protection.
The persistent home volume uses `:z` shared SELinux labeling so its files
remain accessible on SELinux hosts.

### Concurrent sessions via git worktrees

Each run's state volume and container name are derived from the primary
mount's host path, so separate `git worktree` checkouts of the same
repository get separate volumes and containers automatically — no flags
needed. This is the supported way to run multiple agent sessions on the
same repository at once, including from a terminal multiplexer (e.g. one
pane per worktree):

```sh
git worktree add ../myrepo-feature-a feature-a
git worktree add ../myrepo-feature-b feature-b

# In separate panes/terminals:
(cd ../myrepo-feature-a && jailr)
(cd ../myrepo-feature-b && jailr)
```

Each session gets its own container, SSH bridge, and `~/.asdf`/Copilot
state; nothing is shared between them. Use `--state-volume` to opt back
into a shared volume if you want worktrees to reuse the same persisted
tool installs and Copilot config.

### Read-only project mounts

Use `--mount-ro` for projects that should not be modified:

```sh
jailr -m /path/to/active-project \
  --mount-ro /path/to/reference-project \
  --mount-ro /path/to/docs:/workspace/docs
```

The first mount can also be read-only; it remains the working directory.
Commands that need to write to a read-only project will fail. Read-only
applies to that mount only: the same files may still be writable through
another mount or forwarded service. Read-only behavior for nested host
filesystem mounts depends on the container engine and kernel.

### Reusable workspaces

A workspace can be a shell function that reuses a named volume and project
mounts; it is not a separate launcher object. Save a function in `~/.zshrc`
or `~/.bashrc`:

```sh
copilot-platform() {
  jailr \
    --state-volume platform \
    -m "$HOME/src/api" \
    -m "$HOME/src/web" \
    --mount-ro "$HOME/src/docs" \
    -- --add-dir "$HOME/src/web" "$@"
}
```

Replace the example paths with your own, then open a new shell or reload
your shell configuration. Run `copilot-platform` to start the workspace, or
pass extra Copilot options, for example `copilot-platform --model claude-sonnet-5`.
The first mount (`api`) is the starting directory.

Mounting a directory makes it available to the container; `--add-dir`
separately allows Copilot to access it and trusts its `.github/skills` and
`.github/agents`. Add it only for projects you trust. The startup summary
shows mounts but does not show forwarded Copilot options such as `--add-dir`.

### Per-project language/tool versions

Language runtimes and project-specific tools (Node, Go, a JDK, Python,
Terraform/OpenTofu, ...) are deliberately **not** baked into the image.
Instead, `asdf` is preinstalled and its data directory (`~/.asdf`) lives
under `/home/copilot`, which is the persistent home volume (see
[What the launcher does](#what-the-launcher-does)) — so once tools are
provisioned, they persist across runs using the same volume. Each project's
`.tool-versions` selects its versions instead of requiring a shared,
one-size-fits-all global version. `asdf`'s shims directory is put ahead of
the rest of `PATH` for this reason.

The launcher checks the top-level `.tool-versions` file of each mounted
project, including read-only mounts. It lists missing tools by project and,
by default, installs them into the selected volume via `asdf plugin add`/
`asdf install` without prompting. Pass `--no-auto-install-tools` to ask once
instead; declining or running without input then skips provisioning for that
run. `--auto-install-tools` explicitly selects the default behavior. Only the
versions listed at startup are installed; the launcher does not install
unrelated versions from parent or home configuration. You can still install
tools manually inside the container. Some tool installations may require
write access to the project directory. If a missing version is `latest` or
`latest:<filter>`, the launcher stops and asks you to pin a specific version.

Automatic provisioning can execute `asdf` plugin installation code from the
projects' selected plugins. Use `--no-auto-install-tools` when working with
projects you do not trust.

### Environment variables

| Variable | Purpose |
|---|---|
| `GH_TOKEN` / `GITHUB_TOKEN` | GitHub token for Copilot and GitHub CLI; falls back to `gh auth token` |
| `OPENAI_API_KEY` | OpenAI API key for OpenCode |
| `ANTHROPIC_API_KEY` | Anthropic API key for OpenCode |
| `MISTRAL_API_KEY` | Mistral API key for OpenCode |
| `GOOGLE_API_KEY` | Google API key for OpenCode |
| `HUNK_MCP_PORT` | Broker port used when Hunk integration is enabled |
| `JAILR_ENV_FILE` | Alternate user-level env file (default: `~/.config/jailr/.env`) |
| `JAILR_ENGINE` | Force `podman` or `docker` |
| `JAILR_IMAGE`  | Default image name/tag to run |
| `JAILR_AGENT`  | Default agent: `copilot` or `opencode` (default `opencode`) |

### Engine selection

Podman is preferred; Docker is used automatically if Podman isn't on your
`PATH`. Override explicitly with `-e/--engine` or `JAILR_ENGINE`.

## Copilot config and instructions

This section applies when `--agent copilot` is selected (see
[Agent selection](#agent-selection)); for OpenCode, see
[OpenCode config and instructions](#opencode-config-and-instructions) below.

Copilot CLI stores its config, remembered permission approvals, and
session/chat history together under `$HOME/.copilot`. That directory is
stored in the persistent home volume, so it is shared by runs using the
same volume.

Two files are the exception: if `$HOME/.copilot/config.json` and/or
`$HOME/.copilot/copilot-instructions.md` already exist on the **host**,
the container picks up your existing settings instead of starting blank.
If a file doesn't exist on the host, it's just absent inside the container
too (no fallback).

`copilot-instructions.md` is bind-mounted read-only at the same relative
path — it's not written to by the CLI, so edit it on the host if you want
to change it.

If the host has a `~/.agents/skills` directory, it is bind-mounted read-only
at the same path in the container. This hides any skills stored at that path
in the container's state volume. The bundled Hunk skills remain available
from `/usr/local/bin/skills` through each agent's skill-directory
configuration, so this mount cannot hide them.

`config.json` is different: the CLI writes to it at runtime (e.g. to
remember per-directory trust approvals), so it can't simply be bind-mounted
read-only without breaking that. Instead, the host's `config.json` is
mounted read-only to a staging path, and the entrypoint seed-copies it into
the writable volume the *first* time it is used. From
then on, that volume owns its `config.json`: approvals and other
config changes made from inside the container persist across sessions,
and later edits to the host file aren't re-synced (matching how the rest
of `~/.copilot` behaves).

## OpenCode config and instructions

This section applies when `--agent opencode` is selected (the default; see
[Agent selection](#agent-selection)).

OpenCode stores its config, session state, and data under `$HOME/.config/opencode`
and `$HOME/.local/share/opencode` (or similar XDG paths — see `opencode debug paths`).
Those directories live in the persistent home volume, so they're shared by
runs using the same volume.

Two files are the exception, following the same pattern as Copilot CLI
above: if `$HOME/.config/opencode/opencode.json` (or `.jsonc`) and/or
`$HOME/.config/opencode/AGENTS.md` already exist on the **host**, the
container picks them up instead of starting blank. If a file doesn't exist
on the host, it's just absent inside the container too (no fallback).

`AGENTS.md` is bind-mounted read-only at the same path — edit it on the
host if you want to change it. `opencode.json(c)` is seeded into the
writable volume on first use (same reasoning as Copilot's `config.json`):
OpenCode writes to it at runtime, so later changes made from inside the
container persist across sessions, and later host edits aren't re-synced.

## Git configuration

If `~/.gitconfig` exists on the host, the launcher bind-mounts it read-only
at `/home/copilot/.gitconfig` inside the container. This gives `git` inside
the container your identity, aliases, and other global settings without
copying anything into the image or the persistent state volume.

Use `-g/--gitconfig <path>` to mount a different host file instead — handy
if you keep separate profiles (e.g. `~/.gitconfig-work`) and want to pick
one per project:

```sh
jailr -m ~/code/work-project -g ~/.gitconfig-work
```

It's mounted **read-only**: changes made from inside the container (e.g.
`git config --global ...`) do not persist back to the host file. Run those
commands on the host instead.

### Agent forwarding (GPG / SSH)

The launcher forwards your host's `gpg-agent` socket and/or `SSH_AUTH_SOCK`
(ssh-agent) into the container over the same SSH session it always establishes
(see [What the launcher does](#what-the-launcher-does) above). Each integration
is enabled automatically when its host socket is detected. Your private key
material remains strictly on the host — only the live agent socket is
forwarded, plus your GPG public keyrings (`pubring.kbx` / `pubring.gpg`)
read-only.

```sh
# Forward whichever agents are detected:
jailr -m ~/code/my-project

# Opt out of either or both:
jailr -m ~/code/my-project --no-gpg-agent --no-ssh-agent

# Require a specific agent and fail if it is unavailable:
jailr -m ~/code/my-project --gpg-agent
jailr -m ~/code/my-project --ssh-agent
```

Automatic detection skips unavailable agents; explicit `--gpg-agent` or
`--ssh-agent` requires the corresponding agent to be active on your host.
Because `~/.gitconfig` is mounted read-only, Git inside the container inherits
your `user.signingKey`/`gpg.format` and `commit.gpgSign` configuration
automatically.

When SSH agent forwarding is enabled and `~/.ssh/known_hosts` exists on the
host, it is mounted read-only as `/etc/ssh/ssh_known_hosts` so GitHub SSH
remotes can use the forwarded agent without a separate host-key prompt inside
the container.

## Hunk integration

[Hunk](https://hunk.dev/) is a terminal diff reviewer. Its TUI **is expected to run
on the host** — it registers with a local loopback daemon that the `hunk`
CLI talks to. The container only needs the `hunk` CLI **client** (already
installed in the image) plus network reachability to that host daemon,
which the launcher sets up when Hunk integration is enabled. Integration is
enabled automatically when host runtime state is detected; use
`--no-hunk-agent` to opt out or `--hunk-agent` to require it and fail when no
host runtime state is found.
The bundled Hunk skills are available to both agents from
`/usr/local/bin/skills`. OpenCode registers this directory in
`/etc/opencode/opencode.json`; Copilot receives it through
`COPILOT_SKILLS_DIRS`. This includes `hunk-review` and `hunk-extensions`, and
future skills added to the Hunk bundle are included on the next image build. The
`hunk-review` skill gives the agent the `hunk session ...` commands without
needing to be told where they are defined.

To use it:

1. On the host, open a review: `hunk diff` (or `hunk show`, etc.) from the
   same repo root you're mounting into the container via `--mount`.
1. Start your chosen agent; detected Hunk runtime state is forwarded
   automatically: `jailr -m /path/to/repo`. Add `--hunk-agent` to require the
   integration explicitly.
1. Ask the agent to review the live session (e.g. "review the Hunk session
   for this repo") — it will use `hunk session ...` commands to
   navigate/comment, as described in
   [Hunk's agent workflow docs](https://github.com/modem-dev/hunk/blob/main/docs/agent-workflows.md).

Because `--mount` preserves the host's absolute path inside the container,
matching by repo root is predictable as long as you run Hunk on the host
against the exact directory you passed to `--mount`.

Hunk integration forwards the host broker port to the same loopback port
inside the container over the launcher's SSH connection. The Hunk CLI
therefore connects to `127.0.0.1` and retains the broker's loopback-only
security checks. `HUNK_MCP_PORT` selects a non-default broker port when set.
The launcher also mounts the host broker runtime state read-only from
`$XDG_RUNTIME_DIR/hunk-mcp` when available, or `$HOME/.hunk/hunk-mcp`
otherwise. Automatic detection skips Hunk if neither exists; explicit
`--hunk-agent` asks you to start a Hunk window on the host first.

### Hunk broker is shared across all projects by default

The Hunk broker is a single daemon per host: by default, every project has
one daemon on the same port (47657), holding every live session you have
open anywhere. Hunk integration mounts and forwards credentials for that same
daemon into every enabled container, regardless of which project the container
was launched for. In practice this means a container with Hunk integration for
one project can list, read the diff of, navigate, comment on, or clear comments
from **any other live Hunk session on the host**, including ones for unrelated
or confidential projects you happen to have open in another terminal — not just
the repo you mounted into that container. This isn't limited to UI control:
`hunk session review --include-patch` returns full diff content, so the exposure
includes code, not only session metadata. Because detection enables this
integration automatically, use `--no-hunk-agent` for containers that should not
have access to host-side sessions.

If you only ever have one project's Hunk session open at a time, this has
no practical effect. If you keep multiple projects' Hunk sessions open
concurrently (e.g. one per worktree, per the
[concurrent sessions](#concurrent-sessions-via-git-worktrees) workflow
above), give each project its own broker by setting `HUNK_MCP_PORT` to a
different value per project, on **both** the host Hunk invocation and the
matching `jailr --hunk-agent` launch:

```sh
# Project A, host terminal:
HUNK_MCP_PORT=48100 hunk diff
HUNK_MCP_PORT=48100 jailr -m /path/to/project-a --hunk-agent

# Project B, different port — separate daemon, separate session list:
HUNK_MCP_PORT=48101 hunk diff
HUNK_MCP_PORT=48101 jailr -m /path/to/project-b --hunk-agent
```

Each port spins up its own daemon process with its own private session
list, so a container forwarding port 48100 has no visibility into sessions
registered on 48101 — real isolation, not just convention. You have to pick
and reuse a distinct port per project yourself; the launcher does not
assign or remember one for you.

## Container image contents

Built from `ubuntu:24.04`, the image includes:

- GitHub Copilot CLI and OpenCode (both pinned versions, see below) —
  select which one runs with `--agent` (see [Agent selection](#agent-selection))
- `git`, `gh` (GitHub CLI), `glab` (GitLab CLI)
- `asdf`, for provisioning per-project language/tool versions (Node, Go,
  Java, Python, Terraform/OpenTofu, ...) on demand — see
  [Per-project language/tool versions](#per-project-languagetool-versions)
- Common Unix utilities: `make`, `sed`, `gawk`, `grep`, `ripgrep` (`rg`),
  `vim`, `tar`, `jq`
- `shellcheck`
- A C build toolchain (`build-essential`, `llvm`, and the usual CPython
  build dependencies) — several asdf plugins (e.g. Python, Ruby) compile
  their runtimes from source, so this is needed for those installs to
  succeed at all, even though the runtimes themselves aren't baked in
- `mado` (markdownlint-compatible Markdown linter)
- `hunk` (CLI client only — see [Hunk integration](#hunk-integration))
- `openssh-server`, used to accept the launcher's per-run SSH session (see
  [What the launcher does](#what-the-launcher-does) above) — the entrypoint
  aligns the runtime user's UID/GID and seeds the selected agent's config,
  then hands off to sshd as the container's foreground process; the agent
  CLI itself runs inside that SSH session, not the entrypoint

This list is expected to grow — add packages to `Containerfile` as needed.

### Package installation approach

Packages available in Ubuntu's apt repositories (`git`, `make`, `sed`,
`gawk`, `grep`, `ripgrep`, `vim`, `tar`, `jq`, `shellcheck`,
`openssh-server`, `glab`, ...) are installed via `apt-get`, since they're
GPG-signed, mirrored, and get security updates automatically. `gh` is
installed from its own signed apt repository (maintainer's GPG key + sources
file), rather than piping an install script to `bash`.

Tools that need an exact pinned version — Copilot CLI, OpenCode, Hunk,
`mado` and `asdf` — are installed from their official upstream release
tarballs, each verified against a published checksum, following the same
download-verify-extract-install pattern. This keeps every pinned tool's
install on one consistent, auditable pattern instead of a mix of apt repos
and npm.

### Adding custom apt packages

To add extra Ubuntu apt packages to the image without forking or editing
`Containerfile`, pass `EXTRA_APT_PACKAGES`:

```sh
make build EXTRA_APT_PACKAGES="postgresql-client redis-tools"
```

Or, without `make`:

```sh
podman build --build-arg EXTRA_APT_PACKAGES="postgresql-client redis-tools" \
    -t jailr .
```

Packages must be available from Ubuntu's default repos or a repo already
configured in `Containerfile` (e.g. `gh`'s); a genuinely new third-party
repo still requires editing `Containerfile` directly, following the `gh`
block's pattern.

### Updating pinned tool versions

Every pinned tool's version is a build arg with a known-good default. To
bump one:

```sh
podman build --build-arg COPILOT_CLI_VERSION=X.Y.Z -t jailr .
```

Once you've verified the new version works well, update the corresponding
default in `Containerfile`. The pinned tools and their `ARG` names are:
`COPILOT_CLI_VERSION`, `OPENCODE_VERSION`, `HUNK_VERSION`, `MADO_VERSION`,
and `ASDF_VERSION`.
The Ubuntu base image is pinned by digest and should be
refreshed deliberately when updating the base OS.

## Troubleshooting startup

If startup fails, the launcher prints the container's logs before removing
it. To stream logs and retain the container for inspection, run:

```sh
jailr --debug -m /path/to/your/project
```

Debug mode reports startup stages, including the ownership traversal of
the persistent home directory, which includes any tools installed by asdf.
It also keeps the container running if the entrypoint or sshd exits, so
you can inspect it without SSH. The launcher still exits with a failure
status if SSH cannot connect.

When the launcher exits, it prints commands to read the retained
container's logs, open a root shell using `podman exec` (or `docker exec`),
and remove the container. Debug containers are retained even after a
successful session; remove them when finished. Their project mounts remain
accessible until removal.

Debug mode does not enable shell tracing or print forwarded tokens.
Rebuild the image and reinstall the launcher after updating this project
to use the entrypoint diagnostics and keep-alive behavior.

## Known limitations / not yet implemented

- **Windows is not a supported host platform.**

## Licensing

This repository's own code is MIT-licensed (see `LICENSE`). The container
image also bundles unmodified third-party software — most notably GitHub
Copilot CLI, redistributed under its own license — alongside the
functionality this project adds (the launcher, host/container SSH bridge,
Git/Copilot config wiring, and Hunk integration).
See [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) for the full license
text and attribution notices for bundled third-party components.

This project is not affiliated with, endorsed by, or sponsored by GitHub,
Inc. "GitHub" and "GitHub Copilot" are trademarks of GitHub, Inc.
