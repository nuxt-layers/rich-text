# Rich Text contract

> **Summary:** the complete public contract of `@nuxt-layers/rich-text`: the format, every export, type, rule, limit and failure, and the behaviour a conforming implementation or test double must show. A consumer needs no other document.

## Status

| | |
|---|---|
| **Lifecycle** | **Target contract.** Part of it is implemented; it is not evidence of release or verification |
| **Artefact** | `rich-text`: stateless technical library, framework-independent |
| **Package** | `@nuxt-layers/rich-text` |
| **Contract** | `RichText`, version `1` |
| **Implemented** | Package `0.0.0` on `master`: the unversioned exports of §7, with the differences below |
| **Released** | No |
| **Verified** | The target contract is not verified |
| **Canonical records** | The approved Rich Text conceptual design and this contract. The implementation is built from them; existing code is not an authority |
| **Discovery interfaces** | `format-definitions`, `normalise-rich-text`, `validate-field-declaration`, `field-validator`, `validate-rich-text`, `safe-content-tree`, `validate-content-tree`, `validate-content-node`, `discover-rich-text-fields`, `validate-link-destination`, `rich-text-exchange`, `rich-text-errors` |

### Implemented package compared with this contract

| Area | On `master` as specified | Differs or not yet available |
|---|---|---|
| Versioned operations (§6), `RICH_TEXT_VERSIONS`, `RichTextError`, error catalogue | | None of them exists |
| Constants, `RICH_TEXT_META_KEY`, types, `richTextFieldSchema` | Yes | |
| `richTextSchema` | Profile, character and length checks, metadata | No structural or work limits |
| `normaliseRichText` | Normalisation | No length limit |
| `checkRichText` | Profile and image checks, `documentIds` | No limits; accepts non-NFC input; `assetIds` omits ordinary `asset:` links; reports other problems beside `too-long` |
| `parseRichText` | Tree shape and profile restriction | Depth is its only bound; unsafe characters are kept; a parser fault answers the source as text |
| `safeHref` | The listed schemes | Accepts `https:` without `//`, `mailto:` with a query, malformed percent escapes and paths that resolve to an authority |
| `richTextFields` | Declaration order | Silently skips unsupported or conflicting schemas; omits a formatted root string |
| `richTextTreeSchema`, `richTextNodeSchema` | Kinds, fields and links | Accepts any UUID version, empty lists and tables, uneven rows, nested links, misplaced nodes and unsafe characters |

Code against this contract. Use a test double (§12), never a permissive stub, for what is missing.

Words follow their RFC 2119 meaning: **must** is mandatory, **should** recommended, **may** optional.

## 1. Purpose and ownership

| Rich Text owns | Rich Text never does |
|---|---|
| The format, profiles and limits | Store content, or hold state, settings, ports or provider lifecycles |
| Normalisation, source checks and field declarations | Render HTML, edit, translate or convert documents |
| Finding formatted fields in a schema | Authorise, publish, or decide disclosure |
| Conversion to the safe tree, and checking supplied trees | Fetch or resolve any link, document or asset, or check its reputation or existence |
| Its error codes and catalogue | Log, audit, emit events or certify content as safe beyond this format |

A label, name, title or setting is a plain bounded string, not rich text.

| Who | Owns |
|---|---|
| The source owner (the artefact that stores a field) | Field declarations, content, access, tenancy, revisions, storage, publication, disclosure, retention and evidence |
| The owner of a referenced document or asset | Resolving `doc:` and `asset:` identifiers for an authorised reader |
| The renderer or exporter | Markup or output, escaping, accessibility and safe link handling |

## 2. Install and integrate

```json
"@nuxt-layers/rich-text": "github:nuxt-layers/rich-text#master"
```

```ts
import { richTextSchema, parseRichText } from '@nuxt-layers/rich-text'
```

- One entry point, the package root. No other import path is public.
- Native ECMAScript modules with TypeScript declarations; no CommonJS build. Compiled output is committed, so there is no install script or consumer compilation.
- Node.js 22 or later and browsers supporting ECMAScript 2023; server, browser and build-time use.
- `zod` 4 is the schema contract: `richTextSchema` returns a zod schema and `richTextFields` reads one. The host must resolve one compatible `zod` 4. The Markdown parser packages are private.
- Not a Nuxt layer: never in `extends`. No plugin, composition call, initialisation, readiness or shutdown.
- A consumer's lockfile must record the package as its `codeload.github.com` tarball, never `git@github.com`.

If the package or `zod` is missing or incompatible, consumption fails. No alternative dialect is ever substituted.

## 3. Settings, host inputs and permissions

- **Settings:** none. No environment variables, files, registry or ambient state affect a result.
- **Host passes:** nothing. Every input is an argument of the call.
- **Infrastructure:** none.
- **Permissions, tenancy and accounts:** none. No account, tenant, organisation, group or role is accepted or implied. The caller selects and authorises the resource and active context **before** passing protected values, including for preview, validation and export.

Every value derived from a source (text, alternative text, links, identifiers, field paths) is as sensitive as that source and confers no access.

## 4. The format

### 4.1 Dialect

CommonMark 0.31.2 with the GFM 0.29 table and double-tilde strikethrough extensions only. The rules here take precedence over both specifications.

- Raw HTML is literal text, never markup.
- No task lists, extended autolinks, front matter, custom directives or executable components. Unrecognised syntax stays ordinary text.
- Reference definitions follow CommonMark, label normalisation included; the first definition wins; unused definitions produce nothing. Unmatched reference syntax stays literal.
- A soft break stays `\n` inside text; a hard break is a `break` node.
- Code keeps its literal content; its language and info string are dropped. Link and image titles have no meaning.
- A table has the header's column count: missing cells are empty, surplus cells dropped.

### 4.2 Profiles

Every formatted field declares one profile and a maximum source length.

| Profile | Allows |
|---|---|
| `inline` | At most one paragraph: emphasis, strong, ordinary links, line breaks |
| `block` | Inline, plus paragraphs, headings, lists, block quotes |
| `document` | Block, plus strikethrough, inline and block code, tables, rules, document links, asset images |

Text is always allowed. Empty source is valid in every profile and gives an empty tree; whether a field is required is the owner's rule.

### 4.3 Normalisation and characters

Normalisation is Unicode NFC with CRLF and CR turned into `\n`. Nothing is trimmed, translated or otherwise changed.

Control characters other than tab and `\n`, private-use code points and unpaired surrogates are unsafe, in the normalised source and in every derived value, including characters decoded from escapes and entities.

### 4.4 Destinations

An **ordinary destination** is one of these, at most 2 048 code units, with no control character, whitespace, backslash or malformed percent escape:

| Form | Rule |
|---|---|
| `https://…` | Scheme matched without regard to ASCII case; `//` required (incomplete URLs are never repaired); non-empty host; no user information, not even an empty `@` |
| `mailto:…` | Scheme matched without regard to ASCII case; exactly one address with one `@` and non-empty local and domain parts; no `,`, `?`, `#`, `<`, `>` or quote, and no percent-encoding of `,` `;` `?` `#` `&` `@` or of a control character |
| `/…` | A site-relative path starting with exactly one `/`; after percent-decoding once, and after removing dot segments (`%2e` counts as `.`), it must still start with exactly one `/` and hold no backslash or control character |
| `asset:<id>` | `<id>`: 1 to 200 ASCII letters, digits, `.`, `_`, `-`, starting with a letter or digit; the `asset:` prefix is exact lower case |

A **document link** is `doc:` followed by a lower-case UUIDv7 (RFC 9562, version and variant bits included), allowed in the `document` profile only. The prefix is exact.

An **image** needs an `asset:` destination and non-blank alternative text, and is allowed in the `document` profile only. An ordinary link to `asset:` is allowed in every profile.

Any other destination (`http:`, `//host`, `data:`, `javascript:`, unknown schemes) is inert: the link reads as its label. It is **not** a save error. A malformed `doc:` destination is likewise inert; a well-formed `doc:` link outside `document` is `not-in-profile`.

`asset:` and `doc:` values are opaque identifiers, **never navigation URLs**.

### 4.5 Limits

| Limit (`RichTextLimits` member) | Value |
|---|---|
| `maxSourceLength`, `maxFieldLength` | 1 000 000 UTF-16 code units, raw and normalised |
| `minFieldLength` | 1 |
| `maxDepth` | 64 |
| `maxCollectionEntries` | 10 000 per array or object, references and field paths included |
| `maxTableColumns`, `maxTableRows` | 100 and 10 000 |
| `maxEntries` | 100 000 nodes or entries visited or produced per operation |
| `maxAggregateStringLength` | 1 000 000 code units of strings per input or output representation |
| `maxWork` | 10 000 000 logical work units per operation |
| `maxDestinationLength`, `maxAltLength`, `maxPathLength` | 2 048, 2 000, 2 048 |
| `maxMemoryBytes` | 134 217 728 incremental peak per call |
| `maxConcurrentCallsForAcceptance`, `maxConcurrentMemoryBytes` | 4 and 536 870 912 |

- Depth: a root-level node is 1 and each child 1 more; table rows and cells add nothing; schema and syntax traversal count each nesting edge.
- A work unit is one source code unit consumed, one entry visited or produced, one reference expansion or one equivalent bounded step; repeated work counts again. A shared reference counts at each expansion.
- The memory and concurrency rows are acceptance budgets, not caller options.
- Budgets are logical, never wall-clock, so results are deterministic. Nothing is silently truncated.

## 5. Types

```ts
export type RichTextVersion = 1
export declare const RICH_TEXT_VERSIONS: readonly [1]

export type RichTextProfile = 'inline' | 'block' | 'document'
export type RichTextConstruct =
  'paragraph' | 'emphasis' | 'strong' | 'link' | 'break' | 'heading' | 'list' | 'blockquote'
  | 'delete' | 'code' | 'document-link' | 'image' | 'table' | 'rule'

export interface RichTextField { profile: RichTextProfile, max: number }   // closed; max: integer 1..1_000_000
export interface RichTextFieldPath { path: string, profile: RichTextProfile, max: number }

export type RichTextProblem =
  'too-long' | 'unsafe-characters' | 'not-in-profile'
  | 'more-than-one-paragraph' | 'image-without-alt' | 'image-not-asset'
export type RichTextProblemCode = RichTextProblem
  | 'invalid-declaration' | 'invalid-input' | 'invalid-tree' | 'unsupported-schema'
  | 'ambiguous-field' | 'unsupported-version' | 'limit-exceeded' | 'processing-failed'

export interface RichTextCheck {
  problems: RichTextProblem[]          // unique, in the order of the union above; empty: may be saved
  outside: RichTextConstruct[]         // unique, in the order of RICH_TEXT_CONSTRUCTS
  documentIds: string[]                // unique, first occurrence first
  assetIds: string[]                   // unique, first occurrence first
}

export type RichTextDegradation = 'profile' | 'destination' | 'image' | 'character' | 'depth'
```

### 5.1 The safe tree

```ts
export type RichTextNode =
  | { kind: 'text', value: string }
  | { kind: 'paragraph' | 'emphasis' | 'strong' | 'delete' | 'blockquote' | 'list-item', children: RichTextNode[] }
  | { kind: 'heading', depth: 1 | 2 | 3 | 4 | 5 | 6, children: RichTextNode[] }
  | { kind: 'list', ordered: boolean, start: number | null, children: RichTextNode[] }
  | { kind: 'code', value: string, inline: boolean }
  | { kind: 'link', href: string, children: RichTextNode[] }
  | { kind: 'document-link', documentId: string, children: RichTextNode[] }
  | { kind: 'image', assetId: string, alt: string }
  | { kind: 'table', align: ('left' | 'right' | 'center' | null)[], rows: RichTextNode[][][] }
  | { kind: 'break' }
  | { kind: 'rule' }
```

Objects are closed, arrays dense, all listed fields required. Nodes carry no markup.

| Rule | |
|---|---|
| Phrasing | `text`, `emphasis`, `strong`, `delete`, inline `code`, `link`, `document-link`, `image`, `break`, within the profile |
| Blocks | `paragraph`, `heading`, `list`, `blockquote`, block `code`, `table`, `rule` |
| Roots | `inline`: phrasing only. `block`, `document`: blocks, and `text` left as literal fallback |
| Children | `paragraph`, `heading`, `emphasis`, `strong`, `delete`, links: phrasing. `blockquote`: blocks or fallback text. `list-item`: blocks or phrasing (a tight list's items hold phrasing directly). `list`: `list-item` only, at least one |
| Links | No link of either kind anywhere inside a link |
| `list-item` | Only directly inside a list |
| `list.start` | Integer 0..999 999 999 when ordered, otherwise `null` |
| `table` | `align` non-empty; at least one row, the first being the header; every row exactly `align.length` cells; a cell is phrasing and may be empty |
| `link.href` | An ordinary destination (§4.4) |
| `image` | Valid asset id; non-blank `alt` |

A link whose `href` starts `asset:` is a `link` node; the consumer must recognise it **before** ordinary URL handling. How text is split across adjacent `text` nodes is not significant.

### 5.2 Results

```ts
export interface RichTextFailureFact {
  readonly schemaVersion: 1
  readonly source: 'rich-text'
  readonly revision: '1'
  readonly inputCode: RichTextProblemCode
  readonly code: `rich-text.${RichTextProblemCode}`
  readonly category: 'invalid' | 'internal'
  readonly messageKey: `rich-text.${RichTextProblemCode}`
  readonly retry: 'no' | 'unknown'
  readonly outcome: 'rejected' | 'failed'
  readonly parameters?: readonly RichTextFailureParameter[]
}
export type RichTextFailureParameter =
  | { name: 'max', value: number }
  | { name: 'profile', value: RichTextProfile }
  | { name: 'construct', value: RichTextConstruct }

export type RichTextResult<V> =
  | { version: 1, status: 'success', value: V }
  | { version: 1, status: 'failure', failure: RichTextFailureFact }

export type RichTextCheckResult =
  | { version: 1, status: 'accepted', value: RichTextCheck }
  | { version: 1, status: 'rejected', value: RichTextCheck, failures: RichTextFailureFact[] }  // one per problem, same order
  | { version: 1, status: 'failed', failure: RichTextFailureFact }

export type RichTextReadResult =
  | { version: 1, status: 'complete' | 'degraded', value: { tree: RichTextNode[], degradation: RichTextDegradation[] } }
  | { version: 1, status: 'failed', failure: RichTextFailureFact }

export type RichTextFieldValidationResult =
  | { version: 1, status: 'accepted', source: string }                                         // normalised
  | { version: 1, status: 'rejected', problems: RichTextProblem[], failures: RichTextFailureFact[] }
  | { version: 1, status: 'failed', failure: RichTextFailureFact }
export type RichTextFieldValidator = (value: unknown) => RichTextFieldValidationResult
```

### 5.3 Rules, exchange and catalogue

```ts
export interface RichTextLimits {                    // members and values: §4.5
  readonly maxSourceLength: number; readonly minFieldLength: number; readonly maxFieldLength: number
  readonly maxDepth: number; readonly maxCollectionEntries: number
  readonly maxTableColumns: number; readonly maxTableRows: number
  readonly maxEntries: number; readonly maxAggregateStringLength: number; readonly maxWork: number
  readonly maxDestinationLength: number; readonly maxAltLength: number; readonly maxPathLength: number
  readonly maxMemoryBytes: number; readonly maxConcurrentCallsForAcceptance: number
  readonly maxConcurrentMemoryBytes: number
}
export interface RichTextRules {                     // deeply frozen
  readonly supportedVersions: readonly RichTextVersion[]
  readonly profiles: readonly RichTextProfile[]
  readonly constructs: readonly RichTextConstruct[]
  readonly profileConstructs: Readonly<Record<RichTextProfile, readonly RichTextConstruct[]>>
  readonly extensions: readonly ['gfm-table', 'gfm-strikethrough']
  readonly schemes: readonly ['https:', 'mailto:', 'doc:', 'asset:']
  readonly relativePathAllowed: true
  readonly destinationRules: Readonly<{
    documentPattern: string; assetPattern: string; sitePathPattern: string   // RegExp sources; §4.4 is authoritative
    maxLength: number
  }>
  readonly characterRules: Readonly<{
    normalisationForm: 'NFC'; lineEnd: '\n'
    allowedControls: readonly ['\t', '\n']; forbiddenCategories: readonly ['Cc', 'Co', 'Cs']
  }>
  readonly limits: RichTextLimits
}

export interface RichTextSourceExchange { version: RichTextVersion, profile: RichTextProfile, source: string }
export interface RichTextTreeExchange { version: RichTextVersion, profile: RichTextProfile, nodes: RichTextNode[] }
export type RichTextExchange = RichTextSourceExchange | RichTextTreeExchange

export interface RichTextCatalogueDefinition {
  readonly inputCode: RichTextProblemCode
  readonly code: `rich-text.${RichTextProblemCode}`
  readonly category: 'invalid' | 'internal'
  readonly messageKey: `rich-text.${RichTextProblemCode}`
  readonly retry: 'no' | 'unknown'
}
export interface RichTextErrorCatalogue {            // deeply frozen
  readonly schemaVersion: 1
  readonly source: 'rich-text'
  readonly revision: '1'
  readonly definitions: readonly RichTextCatalogueDefinition[]   // order of RichTextProblemCode
}
```

The catalogue has the shape of the Error Normalisation `Catalogue` and may be passed to it unchanged. Rich Text does not depend on that package.

## 6. Versioned operations

```ts
export declare function getRichTextRules(): RichTextResult<RichTextRules>
export declare function getRichTextErrorCatalogue(): RichTextResult<RichTextErrorCatalogue>
export declare function normaliseRichTextSource(version: RichTextVersion, source: string): RichTextResult<string>
export declare function validateRichTextField(version: RichTextVersion, field: RichTextField): RichTextResult<RichTextField>
export declare function createRichTextFieldValidator(version: RichTextVersion, field: RichTextField): RichTextResult<RichTextFieldValidator>
export declare function validateRichText(version: RichTextVersion, source: string, field: RichTextField): RichTextCheckResult
export declare function readRichText(version: RichTextVersion, source: string, profile: RichTextProfile): RichTextReadResult
export declare function validateRichTextTree(version: RichTextVersion, tree: unknown, profile: RichTextProfile): RichTextResult<RichTextNode[]>
export declare function validateRichTextNode(version: RichTextVersion, node: unknown, profile: RichTextProfile,
  context: 'root' | 'phrasing' | 'block' | 'list' | 'table-cell'): RichTextResult<RichTextNode>
export declare function discoverRichTextFields(version: RichTextVersion, schema: unknown): RichTextResult<{ fields: RichTextFieldPath[] }>
export declare function validateRichTextDestination(version: RichTextVersion, candidate: string): RichTextResult<boolean>
export declare function validateRichTextExchange(exchange: unknown): RichTextResult<RichTextExchange>
```

Every operation is synchronous, never throws, and validates its arguments at run time whatever their static types. A `version` that is not a positive safe integer is `invalid-input`; another integer is `unsupported-version`; both answer in result version 1.

| Operation | Behaviour |
|---|---|
| `getRichTextRules`, `getRichTextErrorCatalogue` | The immutable definitions of §4 and §8 |
| `normaliseRichTextSource` | §4.3. `too-long` if the raw or normalised source exceeds the ceiling. Not a character check |
| `validateRichTextField` | A copy of a valid field, else `invalid-declaration` |
| `createRichTextFieldValidator` | A validator bound to that version and field. A non-string value fails with `invalid-input`; a string is normalised, then checked |
| `validateRichText` | The **save check**, below |
| `readRichText` | The **read**, below |
| `validateRichTextTree`, `validateRichTextNode` | Rejects, never repairs: unknown kinds or properties, bad shape or nesting, cycles, unsafe strings or destinations, limits. `invalid-tree`, `unsafe-characters` or `limit-exceeded`. Success answers an independent copy and asserts format safety only. A `list-item` is valid alone only in context `list`; context `list` accepts only a `list-item` |
| `discoverRichTextFields` | §6.3; fields unique and sorted by path |
| `validateRichTextDestination` | `true` for an ordinary destination (§4.4). `false` is a complete answer, not a failure; a non-string is `invalid-input`. `true` for `asset:` never permits navigating to it |
| `validateRichTextExchange` | §6.4 |

### 6.1 Save check

1. The source must already be normalised. A carriage return fails as `unsafe-characters`; any other non-normalised source fails as `invalid-input`.
2. A source over the ceiling or the field's `max` fails early as `too-long`. Early failures have status `failed`, outcome `rejected`, and no references.
3. Violations come from the source syntax, before any tolerant conversion, nested and reference forms included. Raw HTML is text, not a violation.
4. Problems accumulate: `unsafe-characters`, `not-in-profile`, `more-than-one-paragraph` (inline: more than one paragraph or block), `image-without-alt`, `image-not-asset`. Image problems apply only in `document`, where an invalid target takes precedence over missing alternative text for one image; elsewhere an image is `not-in-profile`.
5. `documentIds` and `assetIds` list valid references permitted by the profile, in first-occurrence order; `assetIds` includes ordinary `asset:` links and valid images. Unused definitions and disallowed constructs are excluded. Identifiers from a rejected check are only for showing the authorised source owner what to correct.
6. A check that cannot finish is `failed` and lists nothing. It must never be treated as accepted.
7. A source that passes must read as `complete` at the same version and profile, apart from inert destinations (`destination`). If no valid tree can be built within limits, the check fails.

### 6.2 Read

The source is normalised, bounded and converted to a tree that satisfies §5.1 for the profile. A tree from a read always passes `validateRichTextTree`.

| Source holds | In the tree | Reason |
|---|---|---|
| A disallowed wrapper (heading, list, quote, strikethrough, …) | Its visible children | `profile` |
| Disallowed code | Its literal value as text (block code becomes a paragraph outside `inline`) | `profile` |
| A disallowed image | Its alternative text | `profile` |
| A disallowed table | Each row's text, cells separated by spaces, rows by line breaks | `profile` |
| A disallowed rule | Nothing | `profile` |
| An unsupported destination, or malformed `doc:` | The label | `destination` |
| In `document`, an image without an `asset:` target or alternative text | Its alternative text, if any | `image` |
| An unsafe character | U+FFFD; a destination altered this way is never activated | `character` |
| Nesting beyond the limit | Visible text, if it can be extracted within limits, else failure | `depth` |

`status` is `complete` when `degradation` is empty, otherwise `degraded`; reasons are unique and in the order of the union. An inline tree is phrasing only, successive non-empty blocks separated by a `break`. A source with no visible content gives an empty tree. An invalid profile, a source over the ceiling, exhausted work or a parser fault is `failed`: never an apparently complete fallback. A read is **not** save approval.

### 6.3 Finding formatted fields

`schema` is a zod 4 schema or the equivalent input JSON Schema as plain data. A formatted field is a string schema carrying both `x-rich-text` (the profile) and `maxLength`; `maxLength` counts UTF-16 code units, so a generic JSON Schema validator's code-point count does not enforce it.

- Traverses named object properties, homogeneous array items, local root and definition references (JSON Pointer escaping) and `anyOf`, `oneOf`, `allOf`.
- Optional and nullable wrappers keep the declaration. Identical declarations at one path merge. A property absent from an alternative, or a null-only branch, is not a conflict. In `allOf`, constraints combine and an ordinary constraint does not erase a declaration.
- Paths: a root formatted string is `''`; properties join with `.`; array items add `[]`, for example `blocks[].body`.
- `invalid-declaration`: `x-rich-text` without a valid `maxLength`, or on a non-string.
- `ambiguous-field`: different profiles or maxima, or formatted and plain strings, at one path.
- `unsupported-schema`: remote or unresolved reference, recursion, tuple, pattern or dynamic properties, a property name that is empty or holds `.`, `[` or `]`, contradictory types, or composition whose effective declaration cannot be determined.
- Any failure answers no fields. No callback from the schema is invoked and nothing is fetched. Only trusted schema instances may be passed.

Discovery is not authority to save.

### 6.4 Exchange

A value with `source` is a source exchange, one with `nodes` a tree exchange; both, neither or unknown properties are `invalid-input`. A source exchange runs the save check with the profile and `max` 1 000 000; a failure carries the first problem, and the recipient applies its own field maximum separately. A tree exchange runs tree validation. Producer and recipient must agree a version first; nothing is downgraded or reinterpreted, and no partial value is answered.

## 7. Unversioned exports

These are the exports consumers already use. Their names and signatures do not change. Each is bound to version 1 and adapts the rules above to its older shape.

```ts
export declare function normaliseRichText(source: string): string
export declare function checkRichText(source: string, field: RichTextField): RichTextCheck
export declare function parseRichText(source: string, profile: RichTextProfile): RichTextNode[]
export declare function safeHref(href: string): boolean
export declare const richTextFieldSchema: z.ZodType<RichTextField>
export declare function richTextSchema(field: RichTextField): z.ZodString
export declare function richTextFields(schema: z.ZodType): RichTextFieldPath[]
export declare const richTextNodeSchema: z.ZodType<RichTextNode>
export declare const richTextTreeSchema: z.ZodType<RichTextNode[]>
export declare class RichTextError extends Error { readonly failure: RichTextFailureFact }  // message: failure.code
```

| Export | Behaviour |
|---|---|
| `normaliseRichText` | §4.3. Throws `RichTextError` (`too-long`) past the ceiling |
| `checkRichText` | §6.1 as a `RichTextCheck`, never throwing and never empty when the check did not finish (table below) |
| `parseRichText` | §6.2's tree alone; `[]` on failure. For display only, never evidence that the source is complete or valid |
| `safeHref` | §4.4; `false` for anything else, non-strings included |
| `richTextFieldSchema` | Checks a `{ profile, max }` declaration |
| `richTextSchema` | A string that normalises, then refuses what the save check refuses. Parsing never throws. Length beyond `max` is zod's `too_big` issue; every other problem is a custom issue whose `message` and `params.richText` are the code, with `params.outside`. Metadata: `x-rich-text` (under `RICH_TEXT_META_KEY`) and `maxLength`. An invalid field throws zod's error when the schema is built |
| `richTextFields` | §6.3, but in **declaration order**. Throws `RichTextError` instead of answering a partial list |
| `richTextNodeSchema`, `richTextTreeSchema` | §5.1 checks with no profile: a tree is accepted when it is a valid `document` tree or a valid `inline` phrasing sequence; a node, including a `list-item`, when it may occur in either |

`checkRichText` when the check did not finish:

| Cause | `problems` | Other members |
|---|---|---|
| Source not normalised | `['unsafe-characters']` | Empty |
| `too-long` or `limit-exceeded` | `['too-long']` | Empty |
| Anything else (invalid field, parser fault) | `['not-in-profile']` | Empty, `outside` included: this pairing marks a failed check |

Constants (frozen values): `RICH_TEXT_PROFILES`, `RICH_TEXT_CONSTRUCTS`, `RICH_TEXT_PROFILE_CONSTRUCTS`, `RICH_TEXT_EXTENSIONS` (`gfm-table`, `gfm-strikethrough`), `RICH_TEXT_LINK_SCHEMES` (`https:`, `mailto:`, `doc:`, `asset:`), `RICH_TEXT_VERSIONS`, `RICH_TEXT_META_KEY` (`x-rich-text`), `RICH_TEXT_MAX_DEPTH` (64), `RICH_TEXT_MAX_LENGTH` (1 000 000), `DOC_LINK_PATTERN`, `ASSET_LINK_PATTERN`, `SITE_LINK_PATTERN`, `UNSAFE_CHARACTER_PATTERN`. The patterns are first filters; `safeHref` and §4.4 are stricter and authoritative.

## 8. Errors

| Input code | Category | Retry | Means | Parameters |
|---|---|---|---|---|
| `too-long` | `invalid` | `no` | Source or field maximum exceeded | `max` |
| `unsafe-characters` | `invalid` | `no` | Forbidden source or derived characters | |
| `not-in-profile` | `invalid` | `no` | Disallowed construct; `outside` names it | `profile`, `construct` (the first of `outside`) |
| `more-than-one-paragraph` | `invalid` | `no` | Inline source with several paragraphs or blocks | `profile` |
| `image-without-alt` | `invalid` | `no` | Alternative text missing or blank | |
| `image-not-asset` | `invalid` | `no` | Image target is not a valid asset | |
| `invalid-declaration` | `invalid` | `no` | Invalid profile, maximum or metadata | |
| `invalid-input` | `invalid` | `no` | Wrong type, non-normalised direct check, malformed exchange or context | |
| `invalid-tree` | `invalid` | `no` | Invalid node, field, placement, profile or destination | |
| `unsupported-schema` | `invalid` | `no` | The schema cannot be completely enumerated | |
| `ambiguous-field` | `invalid` | `no` | Conflicting declarations or ambiguous path | |
| `unsupported-version` | `invalid` | `no` | Well-formed but unsupported version | |
| `limit-exceeded` | `invalid` | `no` | Structural, aggregate or work limit exceeded | |
| `processing-failed` | `internal` | `unknown` | Unexpected fault or broken invariant | |

- `code` and `messageKey` are both `rich-text.<inputCode>`.
- `outcome` is `rejected` for a refusal and `failed` when processing could not finish.
- Precedence: version; input shape; declaration or profile; size and processing bounds; content. The first terminal failure wins.
- No source text, reference, path, destination, exception or stack appears in any failure, message or log. Only the approved parameters, never more than one of each name.
- No automatic retry. Correct the input or version and call again; a `processing-failed` needs independent resolution.
- Degradation reasons are read metadata, not errors.

Presenters own wording and translation and must cover every catalogue key and degradation reason, without putting source content into a message.

## 9. Guarantees and consumer obligations

**Guaranteed:** every operation is synchronous, deterministic and pure: no I/O, clock, randomness, network, shared mutable state, cache or caller code; no input is changed and results share nothing with inputs. Calls are safe to repeat and to run concurrently, and cannot affect one another. There are no timeouts, cancellation, transactions, persistence, events, degraded modes or recovery: a call completes when it returns.

Inputs are strings, plain data, dense arrays and trusted schema instances. No value is coerced and no accessor invoked. Deserialise untrusted input before passing it; never pass live proxies or executable objects.

**The source owner must:**

1. Check on the server on **every** save, whatever screen or channel sent it, and store the normalised source.
2. Authorise the actor and apply its own reference, revision and policy rules; a passing check grants nothing.
3. Answer readers a safe tree, never HTML.
4. Treat a failed check or read as failure: save nothing, and show a safe fallback.
5. Revalidate stored content with its owner before adopting tighter rules (§11).

**Whoever draws or converts a tree must:**

1. Validate a tree received from elsewhere.
2. Treat every string as text and escape it for the output context.
3. Recognise `asset:` links, images and `document-link` before URL handling; resolve them through their owner for the current reader and context, and never reuse a resolution across readers or scopes.
4. Show an unresolved, revoked or denied reference as its label or alternative text, indistinguishably, without saying whether it exists.
5. Resolve site-relative links against a trusted origin only.
6. Keep headings, lists, tables, links and alternative text accessible (WCAG 2.2 AA).

## 10. Provided to and consumed from others

**Consumed:** no artefact, in any mode. Only the `zod` and Markdown parser packages.

Rich Text provides; the consumer depends on it, never the reverse. In each row the source owner keeps the information and its permissions, and if Rich Text is absent the consumer must disable or fail the affected feature.

| Consumer | Uses | Exchanged | State of the consumer's side |
|---|---|---|---|
| Publisher | `richTextSchema`, `richTextFields`, `checkRichText`, `parseRichText`, `richTextTreeSchema` | Source in, safe tree and reference identifiers out | Published contract; §11 lists what it must review |
| Help | `checkRichText`, `parseRichText`, `richTextSchema`, safe tree, `document` profile | Help bodies at build time and reads | Published contract; open points below |
| UI | Tree types, validation, link rules | Safe tree and profile in, accessible output | Renderer not yet in its published contract |
| Content Editor | Rules, profiles, field discovery, save check | Source text; the server's check decides | Contract not published |
| Export | `rich-text-exchange`, tree validation, read | Tree exchange in, documents out | Contract not published |
| Page Builder, Media, Template Engine, Profile, Configuration and others with formatted fields | Field declarations, check, read | As above | When each adopts it |
| Error Normalisation | None at run time | Consumers may pass the catalogue to it | Shape agreed (§5.3) |

Open reconciliation, owned by the named consumer:

- **Help** says raw HTML fails its build. Here raw HTML is literal text and no operation reports it, so Help must either accept it as text or detect it itself.
- **Help** can meet "unsafe links fail the build" by refusing a read with `destination` degradation; `checkRichText` alone does not report them.
- **Help** declares the interface `safe-content`; the identifiers are `safe-content-tree` and `validate-rich-text`.
- **UI, Content Editor, Export, Page Builder, Media** must publish the interfaces above before integrated acceptance.

## 11. Versioning and compatibility

- The contract version identifies the dialect, profiles, tree, declarations and diagnostics, independently of the package version. Hosts follow `master` during development.
- Loosening a profile, or widening what the format or its links allow, needs a new architecture decision. Tightening is breaking and is stated in `CHANGELOG.md`.
- Additions that keep existing calls, results and types valid are compatible.

Moving from the implemented package to this contract removes and renames nothing. It does tighten behaviour, so each source owner must review these before adopting it:

| Change | Effect on a consumer |
|---|---|
| Stricter destinations (§4.4) | Some stored links read as their label |
| Limits (§4.5) | Very large or complex content is refused on save and unreadable until shortened |
| Unsafe characters become U+FFFD on read | Only content that never passed a check |
| `checkRichText` lists ordinary `asset:` links in `assetIds` | A consumer refusing content with assets when it has no asset store now also refuses such links |
| `checkRichText` and `normaliseRichText` bounds | Non-NFC input to the check is refused; over-long input to normalise throws |
| `richTextFields` fails on unsupported schemas and lists a formatted root | A schema once silently half-read now throws |
| Tree schemas enforce structure | Hand-built trees that break §5.1 are refused |

## 12. Test doubles

A consumer may use the implemented exports for what the status table marks as matching. For the rest, a double must:

- implement these signatures and result shapes, with the same codes, orders and statuses;
- answer prepared fixtures (§13 at least) and answer everything else as `failed` with `processing-failed`, or `false`, `[]` or a throw as §7 gives for failure;
- never accept a save it has no fixture for, and never produce a node outside §5.1;
- allow failures and degradations to be forced, to exercise the consumer's handling;
- never be selected in production.

A double establishes nothing about this format; only the implementation's conformance does.

## 13. Conformance vectors

`U` is `01928c4e-0000-7000-8000-000000000042`; `F(p, m)` is `{ profile: p, max: m }`. Version is 1 unless shown.

| Ref | Call | Answer |
|---|---|---|
| V01 | `normaliseRichTextSource(1, 'Cafe\u0301\r\n')` | success `'Caf\u00e9\n'` |
| V02 | `normaliseRichTextSource(2, 'a')` | failure `unsupported-version`, `rejected` |
| V03 | `validateRichText(1, '', F('inline', 10))` | accepted, every list empty |
| V04 | `validateRichText(1, 'One.\n\nTwo.', F('inline', 100))` | rejected `['more-than-one-paragraph']` |
| V05 | `validateRichText(1, '## H', F('inline', 100))` | rejected `['not-in-profile']`, `outside` `['heading']` |
| V06 | `validateRichText(1, 'a\r\nb', F('block', 100))` | failed `unsafe-characters`, `rejected` |
| V07 | `validateRichText(1, 'e\u0301', F('block', 100))` | failed `invalid-input` |
| V08 | `validateRichText(1, 'xxxxxxxxxxx', F('block', 10))` | failed `too-long`, `rejected`, `max` 10 |
| V09 | `validateRichText(1, '![](asset:a1)', F('document', 100))` | rejected `['image-without-alt']` |
| V10 | `validateRichText(1, '![x](data:x)', F('block', 100))` | rejected `['not-in-profile']`, `outside` `['image']` |
| V11 | `validateRichText(1, '[x](asset:a1) [y](doc:U)', F('document', 100))` | accepted, `assetIds` `['a1']`, `documentIds` `[U]` |
| V12 | `validateRichText(1, '[a](javascript:alert(1))', F('inline', 100))` | accepted |
| V13 | `readRichText(1, '[a](javascript:alert(1))', 'inline')` | degraded `['destination']`, text `a` |
| V14 | `readRichText(1, '<b>hi</b>', 'inline')` | complete, text `<b>hi</b>` |
| V15 | `readRichText(1, '## H', 'inline')` | degraded `['profile']`, text `H` |
| V16 | `validateRichTextDestination` of `https://example.org/a`, `HTTPS://example.org`, `mailto:a@example.org`, `/about#x`, `asset:a1` | `true` each |
| V17 | The same of `https:example.org`, `http://example.org`, `//example.org`, `/..//example.org`, `/a%zz`, `mailto:a@example.org?subject=x`, `https://u@example.org`, `doc:U` | `false` each |
| V18 | `validateRichTextTree(1, [{ kind: 'link', href: 'javascript:x', children: [] }], 'inline')` | failure `invalid-tree` |
| V19 | `[{ kind: 'strong', children: [{ kind: 'text', value: 'a' }] }]` in `validateRichTextTree` with `inline`, with `document`, and in `richTextTreeSchema` | success; `invalid-tree`; success |
| V20 | Formatted fields declared in the order `b`, `a` | `discoverRichTextFields` answers `a`, `b`; `richTextFields` answers `b`, `a` |
| V21 | `parseRichText` and `checkRichText` on 1 000 001 characters in `block` | `[]`; `['too-long']` |
| V22 | `validateRichText(1, 'a', { profile: 'label', max: 1 })` | failed `invalid-declaration` |
| V23 | A validator for `F('block', 100)` given `'Cafe\u0301'`, then `42` | accepted `'Caf\u00e9'`; failed `invalid-input` |

## 14. Acceptance

An implementation conforms when, through the package root alone:

1. Every export, type, limit, catalogue entry and result variant here exists and behaves as specified, including §13.
2. The full profile and construct matrix, image, link and reference rules, and the CommonMark and selected GFM cases hold; the save check, field validator, exchange and read agree.
3. Every limit is exercised at and beyond its bound with adversarial input; no false acceptance or unbounded work.
4. On a documented reference machine, valid inputs of 10 000 code units or entries answer within 100 ms at p95, and maximum permitted workloads within 5 s (or a deterministic budget failure), over 30 warmed calls, within the memory budgets of §4.5.
5. The catalogue passes the Error Normalisation catalogue check, and nothing discloses source content.
6. Independent Node and browser consumers install and run it without Nuxt, Vue, providers or setup, and upgrade without source changes.

Integrated acceptance belongs to consumers: a real source owner refusing invalid and unauthorised saves despite a bypassed editor, and references resolved, withheld and revoked through their owners.
