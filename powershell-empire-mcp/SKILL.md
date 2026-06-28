---
name: powershell-empire-mcp
description: PowerShell Empire MCP, empire_listeners, empire_stagers, empire_agents, empire_modules, empire_shell, empire_upload, empire_download, empire_credentials, empire_plugins, empire_profiles, empire_bypasses, empire_task_result; use when operating the sec-powershell-empire-mcp server during authorized red team work.
tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - WebFetch
model: sonnet
---

Use this skill when the user wants help operating the `sec-powershell-empire-mcp` server or its Empire REST API tools inside an authorized engagement.

## Scope

- In scope: connecting the MCP server, confirming Empire environment variables, choosing the right Empire tool, sequencing listener/stager/agent/module work, interpreting raw tool output, and packaging results for later reporting.
- Out of scope: initial-access payload design, unauthorized persistence, or any action that is not explicitly covered by the engagement.
- Hard rule: do not assume the user is authorized. If authorization, target, or allowed action is unclear, ask before proceeding.
- State-changing or intrusive actions (`create`, `enable`, `disable`, `delete`, `execute`, `shell`, `upload`, `download`, `credentials`, `bypasses`) require confirmed authorization and a clearly defined target scope before proceeding.

## Quick Setup

The upstream MCP server expects these variables:

- `EMPIRE_URL`
- `EMPIRE_USERNAME`
- `EMPIRE_PASSWORD`

If the user has not registered the MCP server yet, point them at an Opencode MCP config entry that launches the built server, then restart Opencode after saving config changes.

## Recommended Workflow

1. Confirm engagement name, target boundary, and that Empire use is approved.
2. Verify the server is configured with the correct URL and credentials.
3. Start with listener or profile inspection before creating anything.
4. Create stagers only after the listener name, payload type, and delivery path are decided.
5. If the request is about AMSI/AV bypasses, inspect `empire_bypasses` first and only then decide whether any other step is needed.
6. Use agent tools for triage, then module execution only when the objective is clear and approved.
7. Capture every task ID, poll `empire_task_result` until the task reaches a terminal state, and report failures or timeouts explicitly.

## Tool Map

### `empire_listeners`
Use for listing, creating, enabling, disabling, or deleting listeners.

### `empire_stagers`
Use for generating and managing stagers. Keep the listener name and template explicit.

### `empire_agents`
Use for listing agents, checking in on activity, renaming, killing, viewing files, or reviewing tasks.

### `empire_modules`
Use for searching or executing Empire post-exploitation modules. Prefer search first, then execute with a narrowly scoped goal.

### `empire_shell`
Use for direct command execution on a selected agent. Keep commands minimal and attributable.

### `empire_upload` / `empire_download`
Use for controlled file transfer. Always note source and destination paths.

### `empire_credentials`
Use for storing or listing harvested credentials. Treat all output as sensitive.

### `empire_plugins`
Use for plugin listing or execution when the engagement explicitly needs it.

### `empire_bypasses`
Use only to inspect available AMSI/AV bypass options in an authorized validation context.

### `empire_profiles`
Use to inspect malleable C2 profiles before choosing a listener or stager design.

### `empire_task_result`
Use after async operations, module execution, or any tool that returns a task identifier.

## Response Discipline

- Report the exact tool name, arguments, and returned IDs.
- Preserve raw output when it matters; do not summarize away important fields.
- Never repeat any sensitive Empire output verbatim in summaries, including shell output, module output, task results, harvested credentials, tokens, or downloaded file contents, unless the user explicitly asks for raw evidence handling.
- If a step fails, capture the failure and the exact reason before trying a different path.
- Do not invent Empire capabilities that are not present in the MCP tool list.

## Good Defaults

- Prefer read-only inspection before creation or execution.
- Prefer the smallest action that answers the question.
- When the user asks for a sequence, give the shortest safe sequence that gets to the objective.
- When the user asks for a finding or report note, convert the tool output into evidence, impact, and retest language.

## Example Prompts This Skill Should Catch

- "Use Empire MCP to list listeners"
- "Create an Empire stager"
- "Check agent tasks in Empire"
- "Run an Empire module on this host"
- "Show me the available malleable C2 profiles"
