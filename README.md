# Agent Zero CLI Connector Setup

Quick guide for installing and configuring the A0 CLI connector to enable Agent Zero (running in Docker) to access your local filesystem.

## Installation

### Ubuntu/Linux
```bash
curl -LsSf https://raw.githubusercontent.com/agent0ai/a0-connector/main/install.sh | sh
```

### macOS
```bash
curl -LsSf https://raw.githubusercontent.com/agent0ai/a0-connector/main/install.sh | sh
```

### Windows PowerShell
```powershell
irm https://raw.githubusercontent.com/agent0ai/a0-connector/main/install.ps1 | iex
```

## Connect to Agent Zero

1. Run the connector:
```bash
a0
```

2. Select your Agent Zero instance from the host picker (auto-discovered or enter URL manually)

3. Press **F4** to enable remote execution

## Auto-start with tmux (Recommended)

### Start a0 in detached tmux session
```bash
tmux new-session -d -s a0 'a0 --host http://localhost:5080'
```

### Attach to enable remote execution
```bash
tmux attach -t a0
```

Press **F4** to enable remote execution, then detach with `Ctrl+B` then `D`.

### Auto-start on login

Add to `~/.bashrc` or `~/.profile`:
```bash
tmux has-session -t a0 2>/dev/null || tmux new-session -d -s a0 'a0 --host http://localhost:5080'
```

### Manage tmux session
```bash
# Reattach to session
tmux attach -t a0

# Kill session
tmux kill-session -t a0

# List sessions
tmux ls
```

## What this enables

- Agent Zero can read/edit files on your local machine
- Agent Zero can run commands in your local terminal
- Work with local repos without cloning into Docker
- Auto-starts on login, runs in background
