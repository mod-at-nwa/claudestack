# Claude Code in the Stack

Tips for running Claude Code effectively with Ghostty + tmux/tMux.

## The Blit Hell Problem

Claude Code streams output. A lot of it. In tmux, every line triggers a viewport redraw. GPU-accelerated terminals like Ghostty queue these redraws. Queue fills up. System bogs.

**Solution:** Use tMux with viewport throttling enabled:

```bash
# In your tMux.conf
set -g viewport-update-interval 50
set -g output-rate-trigger 500
set -g output-rate-mode adaptive
```

## Session Management

Run Claude Code in a dedicated tmux session:

```bash
# Create session
tmux new-session -s claude

# Detach: Ctrl+b d
# Reattach: tmux attach -t claude
```

Your Claude Code session survives terminal closes, SSH drops, and system sleep.

## Pane Layout

Recommended layout for development:
- Pane 0: Claude Code
- Pane 1: Your editor (vim/nvim)
- Pane 2: Shell for git, tests, etc.

```bash
# Quick setup
tmux split-window -h
tmux split-window -v
```

## Workarounds (Before tMux)

If you're stuck on stock tmux and hitting blit hell:

```bash
# Reduce status line updates during heavy streaming
tmux set -g status-interval 15

# Disable pane borders during streaming
tmux set -g pane-border-status off
```

These are band-aids. Use tMux for the real fix.
