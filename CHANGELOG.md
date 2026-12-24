# Changelog

## Unreleased

### 2026-12-24: target contract established (not implemented)

- `CONTRACT.md` now specifies the complete target for contract version `1`, from the approved conceptual design. Its status table separates what the package does today.
- Target additions: versioned operations with explicit results, the error catalogue, `RICH_TEXT_VERSIONS`, `RichTextError`, resource limits and degradation reasons.
- Target tightenings (breaking under ADR-0011, not yet in the code): stricter link destinations and tree structure, resource limits, and failures where earlier behaviour answered partial results. Contract section 11 lists what consumers review before adopting them.
- Added repository instructions, resources, security, infrastructure and toolchain declarations and the shared Git, editor and Node configuration; corrected the capability classification to `technical`.
- Development toolchain: Node.js 26.14.0 and pnpm 12.25.1; exact `typescript` and `@types/node` versions. Consumers' requirements are unchanged.

### Earlier

- Toolchain (ADR-0013): Node 26.13.0 (`.node-version`), Corepack 0.36.0 and pnpm 12.16.1; `allowBuilds` (none needed); CI caches the pnpm store and, during development, installs without a frozen lockfile and shows any drift. Development only: consumers' requirements are unchanged.
- Versions reset while the platform is in development: the package is `0.0.0` and the contract version `1`. The former tags and releases are withdrawn; consumers follow `master`.
- Documents follow ADR-0010: added `CONTRACT.md`, the complete contract for consumers, with `RESOURCES.md`, `PLAN.md` and `capability.json`; external links moved to `RESOURCES.md`; the README points to the contract for exports. Documentation only.
- Moved to the `nuxt-layers` organisation.
