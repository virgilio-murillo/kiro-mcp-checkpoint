# kiro-mcp-checkpoint

Shadow git checkpoint MCP server for Kiro CLI sessions. Cross-platform.

Part of the [kiro-mcp-servers](https://github.com/virgilio-murillo/kiro-mcp-servers) collection.

## Tools

| Tool | Description |
|------|-------------|
| `init` | Initialize shadow git repo for checkpointing |
| `checkpoint` | Snapshot current state of all files with a message |
| `rollback` | Restore files to a previous checkpoint |
| `branch` | Create a new branch, optionally from a checkpoint |
| `switch_branch` | Switch to an existing branch |
| `diff` | Show changes since last checkpoint or against a ref |
| `list_checkpoints` | List checkpoint history |
| `list_branches` | List available branches |

## Requirements

- Python 3.10+
- `mcp[cli]>=1.0.0`
- `git` available on PATH

## Install

```bash
pip install -e .
```

## Usage

```bash
kiro-checkpoint
```
