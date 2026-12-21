# HYDRA

**A Python execution runtime for Muse AI and MCP-compatible assistants.**

HYDRA connects an AI assistant to a Linux workstation through an authenticated
HTTP API or a Model Context Protocol (MCP) adapter. It provides the execution
layer for Muse AI: the assistant handles reasoning, planning, and tool selection;
HYDRA performs the requested operations on the host.

The runtime is intentionally independent of language models. It does not run an
LLM, invoke a model provider, or initiate an autonomous agent loop.

**Python 3.11+ · Linux · MCP · SQLite · Tailscale**

## Capabilities

| Capability | Description |
| --- | --- |
| Workspace management | List, read, write, edit, and search files within a configured workspace. |
| Command execution | Run shell commands with timeouts, output limits, and optional Bubblewrap isolation. |
| Background jobs | Start, inspect, and terminate jobs; persist job records and logs across runtime restarts. |
| Local memory | Store and retrieve explicit notes using SQLite FTS5 keyword search and graph relationships. |
| System diagnostics | Inspect system resources, Git status, Tailscale connectivity, and runtime configuration. |
| Desktop and browser integration | Capture screenshots, send input, and control a compatible Chromium browser through the Chrome DevTools Protocol (CDP), when configured. |
| Headless video processing | Generate MLT timelines, render with Melt, validate media, and resume checkpointed workflows. |
| Web retrieval | Perform caller-requested web search and fetch public web content with destination checks. |

The MCP adapter exposes 38 tools covering these capabilities. The HTTP API also
provides direct access to runtime operations.

## Architecture

```mermaid
flowchart LR
    A[Muse AI or another MCP host] -->|MCP over stdio| B[HYDRA MCP adapter]
    A -->|Direct HTTP client| C[HYDRA daemon]
    B -->|Authenticated HTTP JSON| C
    C --> D[Workspace and shell]
    C --> E[Jobs and media workflows]
    C --> F[(SQLite memory and job records)]
    C --> G[Optional desktop and browser tools]
    C --> H[Audit log]
```

The daemon runs on the target Linux workstation. Communication can remain on
localhost or use a private Tailscale network for remote access. The MCP adapter
translates tool calls into requests to the running daemon; it does not implement
a separate execution backend.

## Requirements

- Python 3.11 or later. The core runtime uses the Python standard library.
- Linux. Arch Linux with KDE Plasma and Wayland is the primary development target.
- Tailscale is optional for local use and required for the documented private
  remote-access workflow.

Additional system utilities enable specific integrations:

| Integration | Dependencies |
| --- | --- |
| Workspace search | Ripgrep or grep |
| Sandboxed commands | Bubblewrap |
| System diagnostics | Git and Tailscale, as applicable |
| Desktop capture and input | Spectacle or Grim; Ydotool for input |
| Browser automation | Chrome or Chromium with a loopback CDP endpoint |
| Video processing | MLT/Melt, FFmpeg, and FFprobe |

## Quick start

Clone the repository and initialize the workspace and local token:

```bash
git clone https://github.com/shivanshchatgpt-dotcom/HYDRA-.git
cd HYDRA-
bash scripts/install-arch.sh
```

The setup script checks dependencies, creates the required directories, and
generates a token file if one does not exist. It does not install packages,
modify firewall rules, or enable automatic startup.

Start HYDRA in the foreground with its default loopback binding:

```bash
bash scripts/start-daemon.sh
```

In a second terminal, from the repository root, verify the service and run a
small workspace operation:

```bash
curl http://127.0.0.1:8765/health
python3 hydra_client.py list --path .
python3 hydra_client.py exec --command "pwd"
python3 -m hydra.mcp_server --selfcheck
```

The default workspace is `~/hydra-workspace`. Runtime state, including the token,
audit log, databases, and job logs, is stored under `~/.local/share/hydra/`.
Custom paths and runtime options are documented in
[`config.example.json`](config.example.json).

## Muse AI integration

For a Muse AI installation that supports MCP, configure HYDRA as a stdio
server. The example below runs the adapter on the same machine as the daemon.
Replace the example paths with the corresponding absolute paths on your system.

```json
{
  "mcpServers": {
    "hydra": {
      "type": "stdio",
      "command": "python3",
      "args": ["-m", "hydra.mcp_server"],
      "env": {
        "HYDRA_URL": "http://127.0.0.1:8765",
        "HYDRA_TOKEN_FILE": "/home/user/.local/share/hydra/token",
        "PYTHONPATH": "/home/user/HYDRA-"
      }
    }
  }
}
```

Start the daemon before connecting the MCP host. The adapter reads the bearer
token from a file and forwards requests to the configured service URL. Never
publish the token or include its value in a repository or chat message.

For host configuration, available tools, and troubleshooting, see
[the MCP integration guide](docs/MCP_SETUP.md).

### Private remote access

If the assistant connects from another authorized device, configure Tailscale
and restrict access to the intended peers. Once the private network is active,
the daemon can resolve its Tailscale address at startup:

```bash
bash scripts/start-daemon.sh --bind tailscale
```

Use the daemon's private address in the client or MCP adapter configuration.
HYDRA serves HTTP; Tailscale supplies the private network transport in this
deployment. See [the Tailscale setup guide](docs/TAILSCALE_AUTO.md) for network
configuration, pairing, and diagnostics.

## Security and operational limits

HYDRA is a privileged integration for a trusted assistant and workstation,
not a general-purpose multi-tenant execution service.

- Operational API requests require bearer-token authentication. The health
  endpoint is intentionally unauthenticated.
- File operations use workspace path checks. Shell commands run with the host
  user's permissions unless the optional Bubblewrap sandbox is requested.
  The command blocklist is a safety measure, not a security boundary.
- Desktop and browser tools can expose sensitive information and act in
  logged-in applications. Enable the required integrations only when needed.
- Web retrieval checks public destinations and redirects, but these checks do
  not replace network isolation. Requested queries and content may leave the host.
- Audit entries, persistent memory, and job output are stored locally and may
  contain sensitive information. Protect the runtime data directory accordingly.
- Do not expose the daemon directly to the public internet or grant access to
  untrusted clients.

To stop accepting requests, terminate the foreground process with Ctrl+C or
run `python3 hydra_client.py shutdown` locally. Stop any detached jobs separately;
they can outlive the daemon. Token rotation and revocation procedures are in
the [security policy](SECURITY.md).

## Development and testing

```bash
python3 -m unittest discover -s tests -v
python3 -m hydra.mcp_server --list-tools
```

The test suite covers core request handling, workspace checks, background jobs,
memory, web retrieval, MCP tool schemas, browser protocol handling, and video
workflow logic. Native GUI integrations, real browser sessions, Tailscale,
systemd, and headless video rendering also require verification on the target
workstation.

## Repository structure

| Path | Responsibility |
| --- | --- |
| `hydra/daemon.py` | HTTP API and request orchestration |
| `hydra/mcp_server.py` | MCP tool definitions and HTTP adapter |
| `hydra/security.py`, `hydra/sandbox.py` | Authentication, path checks, command policy, and sandbox configuration |
| `hydra/jobs.py`, `hydra/workflows.py` | Persistent jobs and resumable media workflows |
| `hydra/memory_store.py`, `hydra/audit.py` | Local memory and audit records |
| `hydra/browser.py`, `hydra/gui.py` | Optional browser and desktop integrations |
| `hydra/video.py`, `hydra/web.py` | Media processing and web retrieval |
| `scripts/`, `systemd/` | Workstation setup, diagnostics, and optional service configuration |
| `tests/` | Regression and integration-oriented tests |

## Documentation

- [API architecture](docs/ARCHITECTURE.md)
- [MCP integration](docs/MCP_SETUP.md)
- [Desktop integration](docs/GUI_SETUP.md)
- [Browser configuration](docs/BROWSER_SETUP.md)
- [Headless video processing](docs/VIDEO_SETUP.md)
- [Tailscale connectivity](docs/TAILSCALE_AUTO.md)
- [Job persistence and operational requirements](docs/AUTONOMY.md)
- [Security policy](SECURITY.md)
- [Version history](CHANGELOG.md)

HYDRA is currently at version 0.5.0. Its focus is a transparent, locally hosted
execution layer that keeps planning separate from workstation operations.
