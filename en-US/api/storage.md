---
title: Storage & Models
---

FBPX keeps **definitions** (nodes, flows, schemas, seed data) immutable and portable — ready for HTTP or IPFS — while **mutable state** sits behind a host-bound adapter API.

## Two tiers

1. **Node-local storage** (`requires.storage`) — private `kv`, `doc`, or `blob` buckets for a single node (e.g. user settings or API keys marked `sensitive` / `local-only`).
2. **Shared data models** (`type: 'model'` + `requires.models`) — declarative ERD-like schema nodes shared by multiple compute nodes (and across flows).

## 1. Declare a shared model (`type: 'model'`)

Model nodes have no `fn`. They define entities with JSON Schema, keys, indexes, relations, and optional `seed` URIs:

```yaml
ns: spanish-tutor
name: model
type: model
version: 1
qualities: [persistent, exportable]
ports:
  input: {}
  output: {}
entities:
  Card:
    primaryKey: id
    indexes: [word, nextReviewAt]
    seed: ipfs://bafybeig...starter-cards.json
    schema:
      type: object
      required: [id, word, translation]
      properties:
        id: {type: string}
        word: {type: string}
        translation: {type: string}
  ReviewLog:
    primaryKey: id
    relations:
      cardId: {entity: Card, field: id, cardinality: many-to-one}
    schema:
      type: object
      required: [id, cardId, rating, reviewedAt]
```

## 2. Declare `requires` on compute nodes

```yaml
# Node-local private KV store
requires:
  storage:
    settings:
      kind: kv
      version: 1
      qualities: [persistent, sensitive, local-only]

# Shared model entities with least-privilege access
requires:
  models:
    - ref: spanish-tutor/model
      entities:
        Card: [read, write]
        ReviewLog: [read, append]
```

Access modes map directly to the injected methods: `read` (`get`, `find`), `write` / `append` (`put`), and `delete` (`delete`).

## 3. Consume inside `fn`

The runtime injects scoped `storage` and `models` handles into both `NodeBox` and `PortBox`. Access them directly inside `on.input.<port>`:

```js
on.input.save = async () => {
  const {Card} = models['spanish-tutor/model']
  await storage.settings.set('lastWord', $.save.word)
  await Card.put($.save)
  const loaded = await Card.get($.save.id)
  output({saved: $.create(loaded)})
}
```

## 4. Collect requirements & bind an adapter

Use `@fbpx/loader` to discover all storage requirements before booting a flow:

```ts
import {collectStorageRequirements} from '@fbpx/loader'

const manifest = collectStorageRequirements(flow, nodeDefinitions)
// manifest.stores -> node-local stores (check qualities for sensitive/local-only)
// manifest.models -> shared model definitions + every node using each entity
```

Pass a `StorageResolver` into `xNode.create` (or set `flow.storageResolver`):

- **`MemoryStorageAdapter`** — tests and headless runs
- **`LocalStorageAdapter`** — zero-config browser default
- **`HttpStorageAdapter`** — speaks the shared OpenAPI contract (`GET/PUT/DELETE /kv/{store}/{key}`, `POST /models/{model}/{entity}`, `GET/DELETE /models/{model}/{entity}/{id}`, `POST /models/{model}/{entity}/query`)

For initial data on empty stores, use `seedKVStoreIfEmpty` or `seedEntityIfEmpty` with any fetcher (including `RemoteLoader`'s `ipfs://` scheme handler).
