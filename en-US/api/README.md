---
title: API
---

`@fbpx/flow` executes FBPX graphs. All packages are ESM:

```ts
import {
  Flow,
  Link,
  Packet,
  InputPort,
  OutputPort,
  MemoryStorageAdapter,
} from '@fbpx/flow'
```

## Core references

- [Node](/docs/api/node) — defining node behavior and sandboxes
- [Port](/docs/api/port) — input/output ports, schemas, and events
- [Packet](/docs/api/packet) — data flowing between nodes
- [Link](/docs/api/link) — connections and settings
- [Flow](/docs/api/flow) — runtime graph execution
- [Storage & Models](/docs/api/storage) — declarative `requires`, `type: model`, adapters, and seeding
- [Pause, Hold & Lifecycle](/docs/api/lifecycle) — `on.hold`, `on.release`, `on.shutdown`, `step()`, and queue guardrails
