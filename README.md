# FBPX Documentation

<p align="center">
  <img src="assets/fbpx.png" width="120" alt="FBPX logo" />
</p>

Official documentation for **FBPX**, a flow-based-programming ecosystem for building and running dataflow graphs with JavaScript.

The rendered documentation is available at [https://docs.fbpx.io](https://docs.fbpx.io).

## Contents

- [Introduction](en-US/intro/README.md) — what FBPX is and how to get started
- [FBPX CLI](en-US/fbpx/README.md) — the `fbpx` command line tool
- [API Reference](en-US/api/README.md) — the `@fbpx/flow` runtime API
- [Runtime](en-US/runtime/README.md) — the `fbpx-server` runtime
- [Examples](en-US/examples/express.md) — example flows

## Source

The FBPX source code lives in the [fbpx monorepo](https://github.com/fbpx/fbpx). The documentation in this repository describes that system.

## Installation

```bash
npm i @fbpx/cli -g
```

## Development

This repository only contains documentation — there is no build or test step. The site is rendered from this repository at https://docs.fbpx.io.
