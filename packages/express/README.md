# @carapacehq/express

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/carapace-logo-v2-reverse.png">
    <img src="../../assets/carapace-logo-v2.png" alt="Carapace" width="300">
  </picture>
</p>

First-package middleware for the Carapace JavaScript surface.

This package now supports the first Carapace slice:

- capture request and auth telemetry
- emit normalized events
- emit `velocity_burst`, `prompt_injection_signal`, and `tool_abuse_signal`
- run local rules or scoring hooks
- expose narrow policy outcomes: `allow`, `log`, `rate_limit`, `block`
- attach `action`, `flags`, `reasons`, and `score` to the request context
- generate `agent_action_receipt` records for explainable action evidence

## Quick Start

The candidate targets Node.js 24.x and npm 11.x. Other Node/npm versions have not been validated. The package uses ESM. For the current pre-publication demo, follow the [public source quick start](https://github.com/CarapaceHQ/carapace-playground#development).

After package publication, registry installation in an existing Express application will use:

```bash
npm install @carapacehq/express
```

Registry installation is not the verified distribution route for this candidate. Attach the local inspector after your Express application's JSON body parser so body-based detection can inspect `req.body`:

```js
import express from "express";
import { createCarapaceInspector } from "@carapacehq/express";

const app = express();
const inspector = createCarapaceInspector();
app.use(express.json());
app.use(inspector.middleware);
// Register application routes after the middleware.
```

Read the latest receipt:

```js
const receipt = inspector.getLatestReceipt();
```

For shared rule evaluation, pass an `evaluateEvents(currentEvents, priorEvents)` function. The first maintained rule pack lives in `@carapacehq/detection-rules`.

The function should return:

- `hits`
- `flags`
- `reasons`
- `score`
- `action`

Receipts include observed event types, rule hits, score, flags, reasons, and the legacy policy action field.

Treat `receiptId` as an opaque string. New receipts use a random UUID with a `receipt_` prefix, so two requests on the same route can have distinct IDs within one millisecond. Read `ts` and `actor` directly for time and network context. Existing records retain their original IDs.

## Current Behavior and Limits

The legacy middleware has no shadow-mode option. A pre-dispatch `block` returns a JSON error with HTTP 429 in Express and on a Node HTTP response. A value of `rate_limit` in the `x-carapace-action` header recommends throttling. The middleware itself imposes no delay.

Only downstream HTTP 401 and 403 responses emit an `auth_failure` event. This includes permission denials. The status alone cannot identify the cause. If a handler has already sent the headers, for example by streaming a response, they retain the initial assessment. At `res.end()` the request context and receipt still record the final assessment. This later decision cannot prevent an action that already ran.

Every current receipt sets `policy.applied` to `true` without independent host confirmation. Receipts omit the execution outcome and predate the revised `carapace.receipt.v0.1` contract. A receipt alone cannot establish whether downstream business effects succeeded.

## Local storage and reset

Inspector reads and the `onEvent` and `onReceipt` callbacks return independent snapshots. Editing these objects leaves the stored evidence unchanged. Custom evaluators should treat the current events and history as read-only.

Events and receipts use separate in-memory stores capped at 200 records each by default. Restarting the process clears all default state. Calling `inspector.clearEvents()` clears both evidence stores while preserving velocity counts. To start a fresh test run, keep a reference to the tracker and clear it separately.

```js
import { createCarapaceInspector, createInMemoryVelocityTracker } from "@carapacehq/express";

const velocityTracker = createInMemoryVelocityTracker();
const inspector = createCarapaceInspector({ velocityTracker });
// Between test runs, after pending requests finish
inspector.clearEvents();
velocityTracker.clear();
```

The tracker discards idle keys on subsequent requests once their last hit is older than the window (60 seconds by default). Memory use depends on traffic within that window. There is no background cleanup timer or default durable sink.

The built-in tracker accepts `windowMs` and `burstThreshold` (defaults of 60,000 ms and five requests). The middleware records the tracker's window in each burst event. Its default evaluator uses the tracker's threshold unless you override `burstThreshold` on the middleware. Custom evaluators, including the shared rule pack, apply their own scoring thresholds.

Treat IP and user-agent values as unverified context. Rule matches alone cannot prove malicious intent. Default events and receipts omit raw request bodies and query strings, but route paths and network attributes still require appropriate local handling.

## Release Candidate Checks

From the `carapace-js` repository root, before publishing a release candidate:

```bash
npm test
npm pack --dry-run --workspace @carapacehq/express
```

## License

The original middleware code and examples use the [Apache License, Version 2.0](LICENSE) (`Apache-2.0`). Carapace reserves its logos and other brand artwork. See the [repository license section](https://github.com/CarapaceHQ/carapace-js#license).
