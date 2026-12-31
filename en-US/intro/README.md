---
title: Intro
---

FBPX is a flow-based programming ecosystem for TypeScript, Node.js, and the browser. Graphs are written in `.fbp`, nodes in YAML/JS, and definitions can be resolved from local disk, HTTP APIs, npm, or IPFS.

## Core building blocks

- **Flow (`.fbp`)** — declares a `provider`, connects `Node out -> in Node`, and feeds initial inputs (`'value' -> port Node`).
- **Node (`node.yml`)** — defines `ports`, optional npm `dependencies`, optional `requires` (storage/models), and `fn`.
- **Model (`type: model`)** — declarative data schema / ERD artifact with no `fn`, shared across nodes and flows.
- **Runtime (`@fbpx/flow`, `@fbpx/runtime`)** — executes graphs with pluggable loaders, transports, and storage adapters.

## Next steps

- [Installation](/docs/intro/installation) — install the `fbpx` CLI
- [Getting Started](/docs/intro/getting_started) — build and run your first flow
- [CLI Reference](/docs/fbpx) — `run`, `convert`, `compile`, `deploy`, `serve`
- [Storage & Models](/docs/api/storage) — portable `kv`/`doc` storage and shared `type: model` schemas
