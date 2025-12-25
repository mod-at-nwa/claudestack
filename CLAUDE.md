# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

claudestack is the AI-native terminal stack: documentation and configuration for running Claude Code + Ghostty + tmux together effectively.

The core problem: AI streaming output causes "blit hell" in tmux + GPU-accelerated terminals. The solution is tMux (tmux fork with viewport throttling).

## Repository Structure

```
claudestack/
├── README.md           # Main documentation
├── ghostty/
│   └── config          # Ghostty configuration
├── tmux/
│   └── tmux.conf       # tmux configuration
├── tMux/
│   └── README.md       # Points to main tMux repo
└── claude-code/
    └── TIPS.md         # Usage tips
```

## Related Repositories

- **tMux** (PRJ-101-034-tMux) - The tmux fork with viewport throttling

## Philosophy

"Loyalty > features" - we fix the tools we depend on rather than abandon them.
