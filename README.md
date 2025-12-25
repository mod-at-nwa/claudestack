# claudestack

**The AI-native terminal stack: Claude Code + Ghostty + tmux, working together.**

## The Problem

AI coding tools stream thousands of lines of output. When running in tmux inside a GPU-accelerated terminal like Ghostty, every line triggers a viewport redraw. The GPU render queue saturates. Result: **BLIT HELL**.

tmux removed configurable rate limiting (`c0-change-interval`, `c0-change-trigger`) in version 2.1 (2015). The maintainer acknowledged this was too aggressive ([Issue #338](https://github.com/tmux/tmux/issues/338)). Ten years later, AI streaming workloads make this hurt.

Common advice: "Just use Ghostty instead of tmux."

This is a **category error**. Ghostty is a terminal emulator. tmux is a terminal multiplexer. They're different layers. You run tmux *inside* Ghostty. Ghostty can't:
- Persist sessions across disconnections
- Multiplex panes and windows
- Survive SSH drops
- Script workspace automation

Abandoning tmux isn't the answer. Fixing it is.

## The Stack

| Component | Purpose | Status |
|-----------|---------|--------|
| **Ghostty** | GPU-accelerated terminal emulator | Config provided |
| **tmux** | Terminal multiplexer | Config provided |
| **tMux** | tmux fork with viewport throttling | In development |
| **Claude Code** | AI coding assistant | Tips provided |

## Quick Start

```bash
# Clone
git clone https://github.com/mod-at-nwa/claudestack.git
cd claudestack

# Copy configs
cp ghostty/config ~/.config/ghostty/config
cp tmux/tmux.conf ~/.tmux.conf

# For full blit hell fix, install tMux (see tMux/README.md)
```

## Components

### ghostty/
Ghostty configuration optimized for AI streaming workloads.

### tmux/
tmux configuration with sensible defaults. Band-aids only - real fix requires tMux.

### tMux/
Fork of tmux with configurable viewport update throttling. The actual fix.

New options:
- `viewport-update-interval` - Minimum ms between redraws during rapid output
- `output-rate-trigger` - Lines/sec threshold to activate throttling
- `output-rate-mode` - off, fixed, or adaptive

### claude-code/
Tips for running Claude Code effectively in this stack.

## Philosophy

> "Loyalty > features" - we fix the tools we depend on

tmux has decades of development. Legends wrote it. We don't abandon it because an LLM streams fast. We evolve it.

---

*A collaboration between Meldrey and Claude. Writing names in history.*
