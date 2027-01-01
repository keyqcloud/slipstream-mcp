# @keyqinc/slipstream-mcp

MCP server for [Slipstream](https://slipstream.keyq.io) — manage remote devices and execute commands directly from Claude.

[![npm version](https://img.shields.io/npm/v/@keyqinc/slipstream-mcp.svg)](https://www.npmjs.com/package/@keyqinc/slipstream-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## What is Slipstream?

[Slipstream](https://slipstream.keyq.io) is a cross-platform remote desktop, terminal, and device management tool. This MCP server lets you interact with your Slipstream devices directly from Claude — list devices, execute commands, and monitor your infrastructure through natural language.

## How it works

This is a thin **stdio bridge** to Slipstream's hosted MCP endpoint. It connects to
`https://slipstream-api.keyq.io/mcp` with your token and re-exposes its tools over
stdio for local clients (Claude Desktop / Claude Code). The hosted server is the
single source of truth, so the available tools always match — nothing to keep in
sync here.

## Installation

### Claude Desktop (Recommended)

Download the [Desktop Extension](https://slipstream-api.keyq.io/download/latest/slipstream.mcpb) and double-click to install.

### Claude Code (CLI)

Claude Code can use Slipstream's hosted connector directly, with no token and nothing
to install:

```bash
claude mcp add --transport http slipstream https://slipstream-api.keyq.io/mcp
```

Then run `/mcp` in Claude Code and sign in to Slipstream. If the sign-in doesn't work, use the local bridge below.

To use this local bridge instead, add it with the CLI. It's saved in your own Claude
Code settings (`~/.claude.json`), not in the project:

```bash
claude mcp add slipstream --env SLIPSTREAM_TOKEN=pat_your_token_here -- npx -y @keyqinc/slipstream-mcp
```

Keep this order: the name, then `--env`, then `--` and the command. Everything after
`--` is passed to `npx`, so an `--env` placed there never sets the token. Add
`--scope user` before the name to use it in every project.

If your team shares the project's `.mcp.json`, refer to an environment variable and set
`SLIPSTREAM_TOKEN` on each person's machine. Claude Code fills in `${SLIPSTREAM_TOKEN}`
when it starts the server:

```json
{
  "mcpServers": {
    "slipstream": {
      "command": "npx",
      "args": ["-y", "@keyqinc/slipstream-mcp"],
      "env": {
        "SLIPSTREAM_TOKEN": "${SLIPSTREAM_TOKEN}"
      }
    }
  }
}
```

> **Never put the token itself in `.mcp.json`.** It's a project file that gets committed
> and shared.

### Codex CLI

```bash
codex mcp add slipstream --env SLIPSTREAM_TOKEN=pat_your_token_here -- npx -y @keyqinc/slipstream-mcp
```

This writes to your own `~/.codex/config.toml`, not the project.

### Getting Your API Token

1. Sign up at [slipstream.keyq.io](https://slipstream.keyq.io/signup)
2. Go to [Settings → API tokens](https://slipstream.keyq.io/cockpit?tab=settings)
3. Create a token for the assistant and copy the `pat_...` value (it's shown once). Keep it to what the assistant needs:
   - **one org**, not all your orgs
   - **only the capabilities it needs** (with none ticked, it can list and read devices but not run commands)
   - **an expiry** (30, 90 or 365 days, or Never; avoid Never for an assistant)
   - **Ask before running** (every plan, including Free), so each command waits for you to approve it in Slipstream

A list-only token, or one limited to a `secops:` tag, is for REST scripts: MCP refuses both.

### Command Execution Permission

Owners and admins of an org can already run commands there. A **member** needs an owner
or admin to grant it: [Team](https://slipstream.keyq.io/cockpit?tab=team) → the member →
Permissions → enable **Remote Command Execution** (`exec:command`). A token never does
more than its user may.

## Tools

The tool set is served live by the hosted MCP (run `tools/list`, or just ask
Claude what it can do). The following are representative:

### `list_devices`

List all devices with online status, tags, and capabilities.

```
> List my Slipstream devices

● [9] raspberrypi (linux/aarch64) — online [Production] — capabilities: terminal,files,remote
○ [10] ws1 (windows/x86_64) — offline — capabilities: terminal,files,remote
```

### `execute_command`

Run a shell command on a remote device. Supports pipes, redirects, loops, and multi-command chains.

```
> Run "df -h" on device 9

Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk0p2   29G  8.2G   19G  31% /

[exit_code: 0, duration: 22ms, device: 9]
```

```
> Check nginx status and last 5 error log lines on device 15

systemctl status nginx && tail -5 /var/log/nginx/error.log
```

### `device_info`

Get detailed information about a device including tags, capabilities, and connection status.

```
> Tell me about device 9

Device: raspberrypi (linux)
ID: 9
Hostname: raspberrypi
OS: linux (aarch64)
Status: ● Online
Agent Version: 0.1.0
Capabilities: terminal,files,remote
Organization: KeyQ, Inc.
Tags: Production, KeyQ
```

### `exec_history`

View recent command executions on a device.

```
> Show recent commands on device 9

[ok] uname -a — 4/1/2026, 10:08:22 AM (18ms)
[ok] df -h — 4/1/2026, 10:12:45 AM (22ms)
```

## Security

- **Permission-gated**: commands need `exec:command` (owners and admins have it; members only when granted)
- **Scoped tokens**: a token reaches only its org and capabilities, and never more than its user may
- **Ask before running**: optionally, each command waits for a person to approve it
- **Audit logged**: Every command logged with user, device, command text, and result
- **Rate limited**: 60 commands/minute per device
- **Timeout enforced**: 30-second max execution time
- **Output capped**: per stream (stdout, stderr), 64 KB on Free and 1 MB on Pro and above
- **Dangerous command detection**: Flags destructive commands (rm -rf, DROP TABLE, shutdown, etc.)
- **Credential isolation**: Agent strips sensitive env vars from command environment
- **Revocable tokens**: Personal API tokens can be revoked instantly from the dashboard

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `SLIPSTREAM_TOKEN` | Yes | Personal API token (`pat_...`) |
| `SLIPSTREAM_API_URL` | No | API URL (default: `https://slipstream-api.keyq.io`) |
| `SLIPSTREAM_DEBUG` | No | Set to `1` for debug logging |

## Requirements

- Node.js 18+
- A [Slipstream](https://slipstream.keyq.io) account (free tier available)
- At least one device with the [Slipstream agent](https://slipstream.keyq.io/download) installed

## Links

- [Slipstream Dashboard](https://slipstream.keyq.io)
- [Download Agent](https://slipstream.keyq.io/download)
- [Documentation](https://slipstream.keyq.io/docs)
- [KeyQ, Inc.](https://keyq.cloud)

## License

MIT — see [LICENSE](LICENSE)
