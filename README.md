# @nuxt-layers/rich-text

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

A small, stateless TypeScript library that lets any artefact accept formatted text safely. It defines one format, a safe subset of Markdown; checks text before it is saved; and turns saved text into a **safe tree** that a screen can draw with no risk of injected HTML. It needs no framework, service, storage or configuration.

The package holds a working earlier version of the library; [CONTRACT.md](CONTRACT.md) is the target, and its status table records what differs.

## Is it for you?

| It does | It leaves to you |
|---|---|
| Define inline, block and document profiles | Declare your fields and store their content |
| Check a source before saving, and name the documents and images it refers to | Authorise the save and resolve those references |
| Answer a safe tree, never HTML | Draw, edit, translate or export it |

Plain text is not rich text: a label, name or title is an ordinary string.

## Getting started

Add the dependency; supported runtimes are listed in the contract:

```json
"@nuxt-layers/rich-text": "github:nuxt-layers/rich-text#master"
```

This example uses only implemented behaviour:

```ts
import { parseRichText, richTextSchema } from '@nuxt-layers/rich-text'

const body = richTextSchema({ profile: 'block', max: 4000 })
const source = body.parse(input)              // on the server, on every save
const tree = parseRichText(source, 'block')   // for readers; never HTML
```

Depends on `zod` and a Markdown parser; no artefact dependencies.

## Documentation

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | The complete public contract and how to verify conformance |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [SECURITY.md](SECURITY.md) | Reporting a vulnerability |
| [AGENTS.md](AGENTS.md) | Instructions for machine-assisted work |
| [RESOURCES.md](RESOURCES.md) | External references |

MIT licensed: see [LICENSE](LICENSE).
