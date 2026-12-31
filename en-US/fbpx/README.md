---
title: FBPX CLI
---

`fbpx` is the primary command-line tool for running, inspecting, packaging, and deploying flows.

## Commands

| Command | Purpose |
| --- | --- |
| [`run`](/docs/fbpx/run) (`r`) | Execute a `.fbp` flow |
| [`serve`](/docs/fbpx/serve) | Start an FBPX runtime |
| [`graph`](/docs/fbpx/graph) (`g`) | Output DOT graph (pipe to `dot -Tsvg`) |
| [`input`](/docs/fbpx/input) | Show declared IIP inputs |
| [`convert`](/docs/fbpx/convert) (`c`) | Validate and emit flow as YAML or JSON |
| [`deps`](/docs/fbpx/deps) | Show node dependencies |
| [`install`](/docs/fbpx/install) (`i`) | Load definitions and install npm deps |
| [`compile`](/docs/fbpx/compile) | Bundle a node project into `x.json` |
| [`deploy`](/docs/fbpx/deploy) | Publish compiled nodes to the API |
| [`login`](/docs/fbpx/login) / [`tokens`](/docs/fbpx/tokens) | Authenticate and manage tokens |
| [`list`](/docs/fbpx/list) (`info`) | List available nodes |
| [`browserify`](/docs/fbpx/browserify) (`brsf`) | Build a browser bundle |

Additional subcommands: `runtime`, `flowhub`, `cert`, `config`.

## Global flags

- `-v, --verbose` — verbose output
- `-C, --nocache` — bypass cache read/write
- `-P, --purge` — purge cache file
- `-l, --log [level]` — set log level
- `-V, --version` / `-h, --help` — version and help
