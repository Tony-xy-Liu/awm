# Agentic Workspace Manager (awm)

## Purpose & Contents

This is the human guide to the public awm source: what it is, what this repository holds, and how to build it. `ARCHITECTURE.md` describes the internals.

awm coordinates AI coding agents that work in parallel on shared resources. It gives each piece of work its own git worktree, called a scope. It keeps a journal per scope, one ranked search over what the agents know, and background sessions. One MCP server puts all of it in front of Claude Code and other MCP clients.

## What is here

awm is one Rust binary, `awm`, and a set of plugins that run as their own processes. The binary is the gateway: it serves the CLI, HTTP and MCP, and it loads, starts and supervises the plugins.

- `core/crates/` holds the gateway, the CLI, the MCP server and the shared libraries.
- `core/sdk/` holds the frozen plugin SDK release that the plugins build on.
- `core/plugins/` holds four plugins: `cch` drives Claude Code sessions, `reflection` lets a session act on itself and start others, `scopes` manages projects and worktrees, and `kb` serves the journal and search.

This repository is a snapshot of a larger private one, published one commit per release. Some comments and `ARCHITECTURE.md` name plugins, scripts and documents that are not here.

## Build

The container in `core/Dockerfile` holds the toolchain.

```bash
docker build -t awm-build core
docker run --rm -v "$PWD":/src -w /src/core awm-build cargo build --release --locked
```

## Run

```bash
core/target/release/awm bootstrap --state ~/awm-state --awm-root "$PWD"
core/target/release/awm gateway serve --state ~/awm-state
```

`bootstrap` writes `config.toml` in the state folder. `awm --help` lists the commands. Each plugin's `run.sh` starts its binary from `<state>/bin/`, so copy the built plugin binaries there.

## License

MIT. See `LICENSE`.
