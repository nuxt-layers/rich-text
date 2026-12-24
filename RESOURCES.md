# Resources

> **Summary:** every external document this repository relies on, one row each. Other documents name a row here instead of linking out. Software dependencies are not listed.

**Normative** rows bind this repository; **informative** rows explain or guide. **Verified** means read for this file; **Unverified** means relied on but not reviewed for it.

## Governing architecture

Normative, at `nuxt-layers/architecture` commit `b939d6f8f441caa3dd1a955692a0e3c787e80ec5`.

| Entry | Relied on for | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted work (verified) | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/AGENTS.md) |
| Development protocol | Method and acceptance gates (verified) | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/CONTRIBUTING.md) |
| Rich Text design | Approved behaviour behind `CONTRACT.md` (verified) | [stateless-library-record.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/libraries/rich-text/stateless-library-record.md) |
| Rich Text descriptor | Interface identifiers (verified) | [artefact.json](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/libraries/rich-text/artefact.json) |
| ADR-0008 | Compatibility and versioning (unverified) | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0010 | Documentation rules (verified) | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | The format, profiles and safe tree (verified) | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Contract structure and dependencies (unverified) | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain (verified) | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0019 | Framework independence (unverified) | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| Common Engineering Standard | Source directories and test specification (verified) | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/standards/engineering-standard.md) |
| TypeScript Package Standard | Exports and dependencies (verified) | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/standards/typescript-package-standard.md) |
| Capability Standard | Root documents and declarations (verified) | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/standards/capability-standard.md) |
| Security Standard | Hostile input and disclosure (unverified) | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/standards/security-standard.md) |
| Privacy Standard | No stored or disclosed content (unverified) | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/docs/standards/privacy-standard.md) |
| Declaration schemas | Capability, infrastructure and toolchain declarations (verified) | [README.md](https://github.com/nuxt-layers/architecture/blob/b939d6f8f441caa3dd1a955692a0e3c787e80ec5/schemas/README.md) |

## Shared repository resources

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue (verified) | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Technical specifications

| Entry | Kind | Relied on for | Reference |
|---|---|---|---|
| CommonMark 0.31.2 | Normative, unverified | Markdown syntax | [CommonMark](https://spec.commonmark.org/0.31.2/) |
| GFM 0.29 | Normative, unverified | Tables and strikethrough only | [GFM](https://github.github.com/gfm/) |
| Unicode UAX 15 | Normative, unverified | NFC normalisation | [UAX 15](https://www.unicode.org/reports/tr15/) |
| RFC 2119 | Normative, unverified | Requirement words | [RFC 2119](https://www.rfc-editor.org/info/rfc2119/) |
| RFC 3986 | Normative, unverified | URI syntax and dot segments | [RFC 3986](https://www.rfc-editor.org/info/rfc3986/) |
| RFC 6068 | Normative, unverified | `mailto:` | [RFC 6068](https://www.rfc-editor.org/info/rfc6068/) |
| RFC 6901 | Normative, unverified | JSON Pointer in schema references | [RFC 6901](https://www.rfc-editor.org/info/rfc6901/) |
| RFC 9562 | Normative, unverified | UUIDv7 document identifiers | [RFC 9562](https://www.rfc-editor.org/info/rfc9562/) |
| WHATWG URL | Normative, unverified | How destinations are interpreted | [URL Standard](https://github.com/whatwg/url/blob/4f461b81a748443b235840599cea6290df40329a/url.bs) |
| JSON Schema 2020-12 | Informative, unverified | Field discovery input | [JSON Schema](https://json-schema.org/draft/2020-12) |
| WCAG 2.2 | Informative, unverified | Consumer rendering | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |

## Related contracts

Informative: the passages about this library, read for compatibility on 24 December 2026.

| Entry | Relied on for | Reference |
|---|---|---|
| publisher | Use of this library | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/3614298c8c95d376626565b3e521cfa5fbd36589/CONTRACT.md) |
| help | Use of this library | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/7ea9d13a9eaf80148c7128039e60200acb34db9e/CONTRACT.md) |
| error-normalisation | Catalogue shape | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/088f6c790af89357171481287700b4783a7ac263/CONTRACT.md) |
