---
title: Installation
---

Install the FBPX CLI globally:

```bash
npm i -g @fbpx/cli
```

Verify the install and see available commands:

```bash
fbpx --help
```

Common commands:

- `fbpx run <file>` — execute a `.fbp` flow
- `fbpx convert <file> --yaml|--json` — validate and inspect a parsed graph
- `fbpx graph <file>` — emit DOT graph output
- `fbpx install <file>` — install node npm dependencies
- `fbpx compile` / `fbpx deploy` — bundle and publish a node project
- `fbpx serve <file>` — start an FBPX runtime

See the [CLI Reference](/docs/fbpx) for full flags and subcommands.
