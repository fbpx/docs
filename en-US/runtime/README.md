---
title: FBPX Runtime
---

`fbpx-server` runs FBPX flows over the [FBP protocol](http://noflojs.org/documentation/protocol/) (WebSocket, browser proxy, or standalone).

```bash
fbpx-server [options] <file ...>
```

| Flag | Description |
| --- | --- |
| `-t, --type [name]` | Runtime type: `fbpx` or `noflo-nodejs` |
| `-l, --loader [loader]` | Node loader: `remote` or `npm` (default: `npm`) |
| `-h, --host [name]` | Bind hostname |
| `-p, --port [name]` | Listen port |
| `-s, --secure` | Use `wss` instead of `ws` |
| `-S, --secret` | Shared secret required on requests |
| `-n, --start` | Start the graph immediately |
| `-c, --cache` | Cache loaded components |
| `-x, --compat` | NoFlo compatibility mode |
| `-p, --proxy` / `-r, --proxy-server [url]` | Proxy browser runtimes |
| `-b, --bail` | Exit on errors |
| `-L, --loglevel [level]` / `-v, --verbose` | Logging verbosity |
| `-C, --create-cert` | Generate TLS certificate for WebSocket host |
