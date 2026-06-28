# Powershell-empire-mcp-skill

Opencode skill for operating the [sec-powershell-empire-mcp](https://github.com/schwarztim/sec-powershell-empire-mcp) server during authorized red team engagements.

## What This Skill Does

This skill provides guidance for using PowerShell Empire's REST API through the MCP server, including:

- **Listener management** — create, list, enable, disable, delete
- **Stager generation** — generate payloads with various templates
- **Agent control** — list, kill, rename, check files and tasks
- **Module execution** — search and run post-exploitation modules
- **File transfer** — upload/download via agents
- **Credential management** — view and store harvested credentials
- **Bypass inspection** — list available AMSI/AV bypasses
- **C2 profiles** — inspect malleable profiles

## Installation

Copy the `powershell-empire-mcp/` folder into your Opencode skills directory:

```bash
# Global skills
cp -r powershell-empire-mcp ~/.config/opencode/skills/

# Or project skills
cp -r powershell-empire-mcp .opencode/skills/
```

Then restart Opencode.

## MCP Server Setup

Add this to your `opencode.json`:

```json
{
  "mcp": {
    "powershell-empire": {
      "type": "local",
      "command": [
        "node",
        "/path/to/sec-powershell-empire-mcp/dist/index.js"
      ],
      "enabled": true,
      "env": {
        "EMPIRE_URL": "https://your-empire-server:1337",
        "EMPIRE_USERNAME": "your-username",
        "EMPIRE_PASSWORD": "your-password"
      }
    }
  }
}
```

Or use a wrapper script:

```json
{
  "mcp": {
    "powershell-empire": {
      "type": "local",
      "command": [
        "/bin/bash",
        "/path/to/start.sh"
      ],
      "enabled": true
    }
  }
}
```

## Requirements

- [sec-powershell-empire-mcp](https://github.com/schwarztim/sec-powershell-empire-mcp) server built and available
- PowerShell Empire v5+ (BC-Security fork) with REST API enabled
- Node.js 18+

## Security

This skill is for **authorized security testing only**. All Empire actions require explicit authorization and a defined target scope before execution.

## License

MIT
