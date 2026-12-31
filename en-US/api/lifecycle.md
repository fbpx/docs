---
title: Pause, Hold & Lifecycle
---

FBPX supports pausing, single-stepping, and cleanly shutting down running flows without losing held packets silently.

## Node lifecycle hooks

```js
on.hold = () => {
  // Pause timers, animation loops, or external intake
}

on.release = () => {
  // Resume when the flow is released
}

on.shutdown = (done) => {
  // Cleanup on Stop
  if (typeof done === 'function') done()
}
```

## Flow & queue controls (`@fbpx/flow`)

- **`flow.pause()`** — sets status to `'hold'`, holds `ioHandler`, and calls `node.hold()` on every node.
- **`flow.step()`** — releases one held packet in FIFO order.
- **`flow.resume()`** — releases all nodes and drains held packets.
- **`ioHandler.getHeldCount()`** — current count of held packets in memory.
- **`ioHandler.setMaxHeldItems(limit)`** — emits `holdLimitExceeded` and throws loudly if the limit is reached.
- **`ioHandler.exportHeld()`** — exports held packets as `{linkId, packetNr, data}[]`.
- Repeated `ioHandler.hold()` calls never wipe existing held packets.

## Protocol commands (`@fbpx/runtime`)

- `network:pause`, `network:resume`, `network:step`
- `process:hold`, `process:release`

## Packet policy guidance

- **Clocks / animations** (like `model-viewer/render-loop`): stop emitting inside `on.hold` so stale frames don't pile up.
- **Transactions / valuable data**: persist to declared `storage` or `models` stores ([Storage & Models](/docs/api/storage)) and guard with idempotency keys instead of relying on the in-memory hold queue.
