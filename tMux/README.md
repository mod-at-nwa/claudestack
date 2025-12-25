# tMux

**The actual fix for blit hell.**

tMux is a tmux fork that resurrects configurable viewport update throttling.

## Status

**In development.** Phase 1 (fixed-interval throttling) is being implemented.

## New Options

```bash
# Minimum milliseconds between viewport redraws during rapid output
set -g viewport-update-interval 50

# Lines-per-second threshold to activate rate limiting
set -g output-rate-trigger 500

# Rate limiting mode: off, fixed, or adaptive
set -g output-rate-mode adaptive
```

## Build

```bash
git clone https://github.com/mod-at-nwa/tMux.git
cd tMux
sh autogen.sh
./configure --prefix=$HOME/.local
make && make install
```

## Why Fork?

tmux removed `c0-change-interval` and `c0-change-trigger` in version 2.1 (October 2015). The replacement "backoff approach" is hardcoded and not configurable. The maintainer acknowledged this may need revisiting ([Issue #338](https://github.com/tmux/tmux/issues/338)).

We're not waiting. We're fixing.

---

See the [main tMux repo](https://github.com/mod-at-nwa/tMux) for full documentation.
