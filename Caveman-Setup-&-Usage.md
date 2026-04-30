Caveman helps reduce verbose AI assistant responses by enforcing a compressed communication style that keeps technical accuracy while using fewer tokens. This is useful for coding workflows, debugging, code review, and day-to-day AI-assisted development where shorter responses improve speed and reduce token waste.

After setup, the assistant uses Caveman mode during supported interactions so responses stay concise and action-oriented. This guide covers a quick setup and the basic commands needed to get started.

## Prerequisites

Ensure the following are installed:

- Node.js and npm/npx
- A supported AI coding agent such as Claude Code or Codex
- Optional: GitHub Copilot project instructions support, if you want similar behavior there

## Install Caveman

Install Caveman using the recommended skills/plugin flow.

```
npx skills add JuliusBrussee/caveman
```

Depending on your environment, Caveman may also be installed through the Claude plugin flow.

```
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman
```

### Verify installation:

Open your assistant and confirm Caveman is available in the installed skills or plugins list. The project site and release notes describe Caveman as a semantic constraint engine or plugin for Claude Code and Codex.

## Enable Agent Hooks

Depending on the Agent you use, enable the appropriate hooks or instructions so the assistant consistently applies Caveman mode during coding tasks. Hook support is available for Claude Code and Codex, while Copilot relies on instructions rather than the same hook mechanism.

- **Claude**
  Install Caveman through the plugin flow. The bundled hooks activate automatically when the plugin is installed.

- **Codex**
  Enable multi-agent and hooks in `~/.codex/config.toml`, then verify the required PreTool hooks exist in `~/.codex/hooks.json`. Codex support was added in Caveman releases and is documented in the project ecosystem.

- **GitHub Copilot**
  Copilot does not use the same hook model as Claude or Codex, so use repository or project-level instruction files to enforce behavior instead. The Caveman repository includes a Copilot instructions file showing this pattern.

Once installed, use Caveman in your assistant workflow so coding responses stay concise, directive, and token-efficient.

## Basic Usage (command line)

### Activate Caveman mode

Use Caveman in your supported assistant environment after installation. The project describes Caveman as a mode that compresses output style while preserving technical meaning.

### Keep Caveman active for coding tasks

Use Caveman during coding, debugging, and review flows where shorter responses help reduce noise and latency. Release notes and project documentation describe this as the default high-compression usage pattern.

### Disable when needed

Turn Caveman off only when you explicitly want normal conversational output or when clarity rules require temporary fallback. The Copilot instructions file notes that normal style should be used for security warnings, irreversible actions, or user confusion, then resumed after.

## Github Copilot

Copilot do not have hooks like Claude or Codex, so we may have to either manually activate these skills or enable them at project level [github instructions](https://confluenceent.cms.gov/spaces/CMCSMAC/pages/1303598784/Github+Copilot+Instructions+Agents.md) as shown below.

### Very Strict rules to follow

- Before answering coding or codebase related questions, read `graphify-out/GRAPH_REPORT.md` and instructions provided there.

- Enforce caveman full mode. No revert after many turns. No filler drift. Off only: "stop caveman" / "normal mode".

## Codex

You must enable multi agent and hooks in `~/.codex/config.toml`.

`config.toml`

```toml
[features]
multi_agent = true
codex_hooks = true
```

Once properly installed and configured you should notices two PreTool hooks like below in `~/.codex/hooks.json`:

`hooks.json`

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'CAVEMAN MODE ACTIVE. Rules: Drop articles/filler/pleasantries/hedging. Fragments OK. Short synonyms. Pattern: [thing] [action] [reason]. [next step]. Not: Sure! I would be happy to help you with that. Yes: Bug in auth middleware. Fix: Code/commits/security: write normal. User says stop caveman or normal mode to deactivate.'",
            "timeout": 5,
            "statusMessage": "Loading caveman mode"
          },
          {
            "type": "command",
            "command": "[ -f graphify-out/graph.json ] && echo '{\"hookSpecificOutput\":{\"hookEventName\":\"PreToolUse\",\"additionalContext\":\"graphify: Knowledge graph exists. Read graphify-out/GRAPH_REPORT.md for god nodes and community structure before searching raw files.\"}}' || true"
          }
        ]
      }
    ]
  }
}
```