---
title: Getting Started
---

Create a flow file `hello_world.fbp`:

```text
provider ./{ns}.{name}.yml

'Hello World!' -> msg Log(console/log)
```

Create the matching node definition `console.log.yml`:

```yaml
title: Console Log
ns: console
name: log
ports:
  input:
    msg:
      type: string
fn: 'console.log($.msg)'
```

Inspect or validate the graph:

```bash
fbpx convert hello_world.fbp --yaml
fbpx input hello_world.fbp
```

Run it:

```bash
fbpx run hello_world.fbp
# Hello World!
```

## Context vs. input packets

Prefix an input port with `@` to store the value as node context inside the flow instead of emitting it as an IIP:

```text
provider ./{ns}.{name}.yml

'Hello World!' -> @msg Log(console/log)
```

## Using npm dependencies

Declare packages under `dependencies.npm`; inside `fn`, hyphenated names use underscores (`rss-parser` → `rss_parser`):

```yaml
title: Say.js
ns: console
name: say
ports:
  input:
    msg:
      type: string
dependencies:
  npm:
    say: latest
fn: 'say.speak($.msg)'
```

Install declared dependencies from your project directory (with a `package.json`):

```bash
fbpx install hello_world.fbp
```

## Async handlers & output

Use `on.input.<port>` for stateful or async nodes, and emit packets via `output({port: $.create(value)})`:

```yaml
ns: demo
name: echo
async: true
ports:
  input:
    in:
      type: string
      async: true
  output:
    out:
      type: string
fn: |
  on.input.in = async () => {
    output({out: $.create($.in)})
  }
```

For persistent data without hardcoding `localStorage` or a specific database, see [Storage & Models](/docs/api/storage).
