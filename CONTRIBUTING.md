# Contributing to inter-agent

This repository tracks compatible revisions of `core`, `pi`, `claude-code`, and `opencode` as Git submodules.

## Clone with submodules

```bash
git clone --recurse-submodules https://github.com/arcanemachine/inter-agent.git
cd inter-agent
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Making changes

Make and commit changes inside the owning child repository, following that repository's own docs. Then update the submodule pointer here. See [`ARCHITECTURE.md`](ARCHITECTURE.md) for repository boundaries.

## Coordinated checks

Run cross-repository validation from the ecosystem root:

```bash
scripts/run-checks.sh
```

This builds and clean-installs the pinned revisions of Core, Pi and Claude Code. It runs offline, so install the dependencies of each part once first. Then it tests direct messages, broadcasts, channels, kicks, isolated buses, and TLS without touching your running bus or publishing packages.

## Issues

- [Core issues](https://github.com/arcanemachine/inter-agent-core/issues)
- [Pi issues](https://github.com/arcanemachine/inter-agent-pi/issues)
- [Claude Code issues](https://github.com/arcanemachine/inter-agent-claude-code/issues)
- [OpenCode issues](https://github.com/arcanemachine/inter-agent-opencode/issues)
- [Ecosystem issues](https://github.com/arcanemachine/inter-agent/issues)
