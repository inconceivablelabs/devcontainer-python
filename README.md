# Python Devcontainer Image

Shared development container image for Python projects with Claude Code, Node.js, and common development tools.

## What's Included

- Python 3.12 (Debian 13 "trixie")
- Node.js 22.x LTS
- Claude Code (native installer)
- Beads task tracking (`bd`) with Dolt backend
- Dolt (version-controlled SQL database; pinned to match the dev-services server)
- AWS CLI v2
- rbw (unofficial Bitwarden CLI) for secrets management
- Databricks CLI (Go binary pinned by version and SHA256; auth state persists via core's `python-dev-databricks-config` volume; see [Databricks CLI](#databricks-cli))
- Common Python tools: poetry, pipx, ruff, pyright, pre-commit, pytest, httpx, pydantic
- Bun v1.3.14 (JS runtime/package manager; required by bun-based Claude Code plugins, e.g. telegram)
- Development utilities: git, gh, ripgrep, fd, jq, tmux, vim

## First-Time Host Setup

Before using this devcontainer, create the shared config directories on your host machine. This only needs to be done once per machine.

```bash
# Create shared config directory
mkdir -p ~/.config/claude-shared

# Initialize the Claude config file (IMPORTANT: must be a file, not directory)
echo '{}' > ~/.config/claude-shared/.claude.json

# Create directories for beads and journal
mkdir -p ~/.config/claude-shared/.beads
mkdir -p ~/.config/claude-shared/.private-journal

# Create secrets directory
mkdir -p ~/.secrets
touch ~/.secrets/.env  # Add your secrets here (ANTHROPIC_API_KEY, etc.)
```

## Using in a New Project

1. Copy the `.devcontainer/` directory from this repo into your project. It includes a reference `devcontainer.json` and `start-dolt.sh` for the Dolt server.

2. Customize `devcontainer.json` for your project (add mounts, env vars, extensions, etc.)

3. Open the project in VS Code and select "Reopen in Container"

The reference config in `.devcontainer/devcontainer.json` includes the minimal setup: the base image, Dolt volume mount, and startup hooks. See the claude-remote workspace for a full example with secrets, SSH keys, and additional volumes.

## Extending: Shared Core vs Project-Specific (Layering Model)

`devcontainer.json` has **no `extends`/`include`** — so shared config cannot propagate by copying the file, because a copied file drifts the moment a project customizes it. Instead, config is layered so each tier updates independently:

| Tier | Mechanism | Updates by | Examples |
|------|-----------|------------|----------|
| **Shared tools** | this base image | image rebuild + repull | python, node, uv, git tooling, duckdb, databricks |
| **Shared config** | the `inconceivablelabs/devcontainer-core` Feature¹ | bumping/floating the Feature ref | shared mounts, `BEADS_*` env, volume-perms fix, serena setup, knowledge/skills + Dolt wiring |
| **Project system tools** | a devcontainer Feature (or a thin `FROM <this image>` Dockerfile for tools with no Feature) | editing the project's `devcontainer.json` | terraform (`ghcr.io/devcontainers/features/terraform:1`) |
| **Project language deps** | `uv.lock` / `requirements.txt` via the `install-deps` hook | editing the lockfile | the repo's own Python packages |

A project's `devcontainer.json` then stays **thin and purely project-specific**: `image` + `features: { core, <project tools> }` + any project mounts/deps. Shared changes land by updating the base image or the `core` Feature — **never** by editing or re-copying the project file. Project extensions (e.g. terraform) live in a different layer, so they never conflict with shared updates.

**Why this works:** the dev container CLI *merges* `mounts`, `containerEnv`, and lifecycle commands (`onCreate`/`postCreate`/`postStart`) from the base image, every Feature, and the project `devcontainer.json` — all lifecycle commands run (Feature-contributed ones first), and mounts/env are additive ([spec](https://containers.dev/implementors/spec/)). So a Feature can carry shared setup that every project inherits automatically.

> ¹ The `devcontainer-core` Feature is being built (bead `dc-1y1`). Until it lands, shared config still lives in the reference `devcontainer.json` and is propagated by re-copying — the drift this Feature eliminates.

## How It Works

### Shared vs Project-Specific Data

| Data | Storage | Shared Across Projects? |
|------|---------|------------------------|
| Claude Code settings, hooks, plugins | `~/.claude/` (Docker volume) | Yes |
| MCP servers, OAuth | `~/.claude.json` (bind mount) | Yes |
| Beads tasks (Dolt databases) | `~/.dolt-server/` (Docker volume `dolt-data`) | Yes |
| Beads metadata & JSONL | Project `.beads/` directory | Per project |
| Private journal | `~/.private-journal/` (bind mount) | Yes |
| AWS credentials | `~/.aws/` (Docker volume) | Yes |
| rbw config & vault cache | `~/.config/rbw/` (Docker volume) | Yes |
| Databricks CLI config & OAuth token cache | `~/.databricks/` (Docker volume, via core `DATABRICKS_CONFIG_FILE`) | Yes |
| Session history | `~/.claude/projects/` | Per project path |
| pip cache | `~/.cache/pip/` (Docker volume) | Yes |

### Why Bind Mounts vs Docker Volumes?

- **Bind mounts** (`${localEnv:HOME}/...`): Data stored on your host, survives container deletion, easily backed up
- **Docker volumes** (`source=volume-name`): Data managed by Docker, faster I/O, persists across rebuilds

## Updating the Base Image

When you need to add tools or change the base configuration:

1. Clone this repo:
   ```bash
   git clone https://github.com/inconceivablelabs/devcontainer-python.git
   cd devcontainer-python
   ```

2. Edit the `Dockerfile`

3. Commit and push to `main`:
   ```bash
   git add Dockerfile
   git commit -m "Add new tool X"
   git push
   ```

4. GitHub Actions automatically builds and pushes to `ghcr.io/inconceivablelabs/devcontainer-python:latest`

5. In your projects, rebuild containers to get the update:
   - VS Code: `Ctrl+Shift+P` → "Dev Containers: Rebuild Container"
   - CLI: `devcontainer up --remove-existing-container`

### Manual Build Trigger

To rebuild without changing the Dockerfile, go to [Actions](https://github.com/inconceivablelabs/devcontainer-python/actions) and click "Run workflow".

## Pulling Updates in Projects

When the base image is updated, your existing containers won't automatically update. To get the latest:

**VS Code:**
1. `Ctrl+Shift+P` → "Dev Containers: Rebuild Container"

**CLI:**
```bash
docker pull ghcr.io/inconceivablelabs/devcontainer-python:latest
devcontainer up --remove-existing-container
```

## Updating a Pinned Tool

Everything the image downloads is pinned, so a rebuild gives the same tools until someone
changes a pin (dc-f8id). Apt packages, Node 22.x and Claude Code still float on purpose.

| What | Where | Who updates it |
|------|-------|----------------|
| Base image | digest on the `FROM` line | Dependabot PR |
| Python tools | `requirements.in` (names), `requirements.txt` (versions + hashes) | Dependabot PR |
| GitHub Actions | commit SHAs in the workflow | Dependabot PR |
| Downloaded binaries (AWS CLI, duckdb, rclone, databricks, ...) | `<TOOL>_VERSION` and `<TOOL>_SHA256` in the `Dockerfile` | By hand |
| `bd` and `dolt` | `BEADS_VERSION`, `DOLT_VERSION` + `DOLT_SHA256` | By hand, together with the dev-services stack |

Pull requests run the full build without publishing, so merge only on green.

**A downloaded binary:** change the version and the hash together. GitHub lists each release
file's hash:

```bash
gh api repos/<owner>/<repo>/releases/tags/<tag> --jq '.assets[] | "\(.name) \(.digest)"'
```

If the digest is `null` (older releases) or the file is not on GitHub (AWS CLI), download it
and run `sha256sum` on it. A wrong hash fails the build at that step.

**A new Python tool:** add its name to `requirements.in`, then run the `uv pip compile` command
from the first lines of `requirements.txt`. Existing versions stay put unless you pass `--upgrade`.

## Dolt Server (Beads Backend)

Beads v0.56+ uses Dolt as its storage backend. A shared Dolt SQL server starts automatically on container startup via `postStartCommand`.

**How it works:**
- Server root: `/home/vscode/.dolt-server/` (persisted in `dolt-data` Docker volume)
- Port: 3307 (localhost)
- Startup script: `.devcontainer/start-dolt.sh` (idempotent, safe to re-run)

**For new projects using Beads:**
```bash
cd your-project
bd init --prefix your-project
```

This creates a `beads_your-project` database on the shared server automatically.

**Manual restart:**
```bash
kill $(cat /home/vscode/.dolt-server/sql-server.pid)
.devcontainer/start-dolt.sh
```

**Logs:** `/home/vscode/.dolt-server/sql-server.log`

## Databricks CLI

The Go CLI from [databricks/cli](https://github.com/databricks/cli), not the legacy PyPI
`databricks-cli`. Two layers set it up:

- **The binary comes from this image.** The `Dockerfile` pins `DATABRICKS_CLI_VERSION` and
  `DATABRICKS_CLI_SHA256` and the build fails if the download does not match the hash. The
  hash is written down at bump time rather than fetched during the build, because a sums file
  fetched next to the tarball would change along with it (dc-6c06).
- **The config and login come from the `core` Feature (1.5.0+).** It mounts the
  `python-dev-databricks-config` volume at `~/.databricks` and sets
  `DATABRICKS_CONFIG_FILE=/home/vscode/.databricks/.databrickscfg`, so the profiles file and
  the OAuth `token-cache.json` sit together in the volume and survive rebuilds (dc-1li). On
  claude-remote the config sets `auth_storage = plaintext` and a `default_profile` in its
  `[__settings__]` section; pass `--profile` anyway.

### Logging in and checking a login

```bash
databricks auth login --host <workspace-url> --profile <name>   # writes into the volume
databricks auth profiles                                        # Valid = YES when usable
```

A rebuild does not need a new login. One is needed only when the refresh token itself
expires. A routine refresh replaces the access token but keeps the same refresh token
(observed 2026-10-14, dc-1li), so a copy of the volume stays usable until the next full login.

**Check a login from a writable copy of the volume, never a read-only mount.** Read-only, the
CLI cannot save the refreshed access token, so `auth profiles` reports `Valid NO` once the
access token has expired even though the login is fine.

`.devcontainer/backup/backup.sh` (claude-remote) copies `~/.databricks` offsite nightly and
logs `Databricks CLI config: OK`. After a fresh login, a manual run puts the new token offsite
the same day.

### Bumping the version

1. Read the release notes from the current version to the new one
   (`gh api 'repos/databricks/cli/releases?per_page=40'`), looking for `Breaking` and for
   changes to `auth`, profiles or `DATABRICKS_CONFIG_FILE`.
2. Update both ARGs together. Take the hash from the release's
   `databricks_cli_<version>_SHA256SUMS`, the `linux_amd64.tar.gz` line.
3. Push to `main`; the image builds as in [Updating the Base Image](#updating-the-base-image).
   Containers pick it up on rebuild ([Pulling Updates in Projects](#pulling-updates-in-projects)).
4. In a rebuilt container, `databricks --version` shows the new version and
   `databricks auth profiles` still shows the profile `Valid YES` with no new login.

### Updating one live container without a rebuild

The binary sits on the container's overlay, so this lasts until that container is rebuilt
(which then installs the image's pinned version). Run one line at a time; stop if the
checksum line does not print `OK`.

```bash
V=1.34.0
cd /tmp
curl -fsSLO "https://github.com/databricks/cli/releases/download/v${V}/databricks_cli_${V}_linux_amd64.tar.gz"
curl -fsSLO "https://github.com/databricks/cli/releases/download/v${V}/databricks_cli_${V}_SHA256SUMS"
grep linux_amd64.tar.gz databricks_cli_${V}_SHA256SUMS | sha256sum -c -
sudo tar -xzf databricks_cli_${V}_linux_amd64.tar.gz -C /usr/local/bin databricks
databricks --version
databricks auth profiles
```

The config and login live in the volume, not next to the binary, so swapping the binary
keeps the login.

## Troubleshooting

### "No such file" errors on container start

The bind mounts require files/directories to exist on your host before starting the container. Run the First-Time Host Setup commands above.

### MCP servers not showing up

MCP servers are stored in `~/.claude.json` under project-specific keys. To make them available globally, move them to the root `mcpServers` key:

```json
{
  "mcpServers": {
    "your-server": { ... }
  }
}
```

### Claude Code shows npm deprecation warning

The image uses the native Claude installer. If you see npm warnings, you may have an old cached image. Run:
```bash
docker pull ghcr.io/inconceivablelabs/devcontainer-python:latest
```
Then rebuild your container.

## Projects Using This Image

- [health_condition_poc](https://github.com/inconceivablelabs/health_condition_poc)
- [personal-assistant](https://github.com/inconceivablelabs/personal-assistant)
