Graphify helps generate a semantic map of the codebase, making it easier to understand relationships between modules, services, and functions. This is useful for onboarding, debugging, and working with AI-assisted tools—providing instant, 71.5x more token-efficient context for AI assistants. For more details refer [graphify official docs](https://github.com/safishamsi/graphify).

After setup, the assistant reads graphify-out/GRAPH_REPORT.md and uses the generated graph instead of scanning or grepping raw files—resulting in faster, more accurate, and token-efficient responses.


This guide covers a quick setup and the basic commands needed to get started.

## Prerequisites

Ensure the following are installed:

Python (3.10+ recommended)
pip (comes with Python)
uv (recommended for faster installs)

## Install Graphify
Install graphify either via uv or pip
```
# via uv
uv pip install graphify

# via pip
pip install graphify
```

### Verify installation: 
```
graphify --help
```

## Enable Agent Hooks
Depending on the Agent you use, enable the appropriate hooks by running the commands provided below. These will add the necessary skills and instructions to AGENTS.md file, that ensures the assistant checks Graphify output before scanning raw code. 

- Codex `graphify install --platform codex`
- Github Copilot `graphify install --platform copilot`
- Claude `graphify install (auto-detected) or graphify install --platform windows`

Once installed, open your assistant and you can see the slash command `/graphify` and for codex it will be `$graphify`

## Basic Usage (command line)

### Build the initial graph
Run Graphify against the repository to build the graphs. It generates a semantic representation of the project based on the current directory.
_Note:- this has to be done initially and once_
```
graphify .
```
### Updating the Graph
Re-run Graphify as the codebase changes.

#### Full update
```
graphify . --update
```
#### Check if update is needed (safe for cron/jobs)
```
graphify check-update ./lib
```
