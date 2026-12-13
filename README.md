# carapace-js

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/carapace-logo-v2-reverse.png">
    <img src="assets/carapace-logo-v2.png" alt="Carapace" width="380">
  </picture>
</p>

JavaScript SDKs and middleware for Carapace.

Support Carapace on Patreon: <https://www.patreon.com/carapacehq>

## First Package

The first package owned by this repo is:

- `@carapacehq/express`

Its job is to capture risk telemetry from an Express app, normalize those events, hand them to local scoring and policy hooks, and produce agent action receipts.

## Scope

This repo will own:

- JavaScript install paths for Carapace
- middleware and helper packages
- local integration examples
- test fixtures for the first API protection loop

## Layout

- `packages/express/`

## Current Middleware Surface

The first middleware surface is now live:

- request, auth-failure, velocity-burst, prompt-injection, tool-abuse, and policy events
- an event-sequence evaluator hook so rule packs stay separate from the SDK repo
- a local inspector surface for event capture, receipts, and policy summaries
- a reference integration consumed by `carapace-playground`

## `@carapacehq/express`

The first package exports:

- `createCarapaceMiddleware()`
- `createCarapaceInspector()`
- event factory helpers for the first supported event set
- `createAgentActionReceipt()`
- detection helpers for prompt injection and tool abuse
- a default local evaluator for narrow local-first installs

## Development

Use Git, Node.js 24.x, and npm 11.x for this candidate. Other Node/npm versions have not been validated. The package is ESM JavaScript and has no build step. For the runnable demo and sibling-checkout instructions, use the [playground quick start](https://github.com/CarapaceHQ/carapace-playground#development).

```bash
npm test
npm pack --dry-run --workspace @carapacehq/express
```

Before publishing, include `@carapacehq/express` in the packed-tarball smoke test from the steering release sequence.

The current root `lint` script is a placeholder, not a lint check. The supported verification above uses the actual tests and package inventory.

## Current Receipt Limits

The legacy middleware has no shadow-mode option. A pre-dispatch `block` returns HTTP 429; `rate_limit` is a policy label without built-in throttling. Receipts always set `policy.applied` to `true` and do not independently confirm host application or execution outcomes. Events and receipts use separate in-memory stores capped at 200 records each by default. This is not the revised `carapace.receipt.v0.1` profile.

## License

The original JavaScript SDK and Express middleware, including their tests and documentation, in this repository are licensed under the [Apache License, Version 2.0](LICENSE) (`Apache-2.0`).

**Brand assets.** Carapace reserves all rights in its original shield, logos, wordmarks and other brand artwork. The Apache grant excludes these assets. Use your own branding for a fork. Section 6 of the license explains how you may identify the origin of the software.

Third-party materials retain their own terms. See [contribution guidance](CONTRIBUTING.md) before submitting changes.
