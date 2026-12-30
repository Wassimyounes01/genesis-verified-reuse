> [!NOTE]
> **Moved to `genesis-suite`.** Keep your current installation. For updates and new issues, use the maintained project. This repository preserves the previous version and its history.
>
> **[Open genesis-suite](../../../../genesis-suite/tree/codex/initial-release/modules/genesis-verified-reuse)** · [Download this component only](../../../../genesis-suite/releases/download/standalone-2026.12/genesis-verified-reuse.zip)

![Product flow](docs/cover.svg)

# Verified Reuse

Find out whether an existing AI draft can serve as a **starting point** for a repeat request. The tool checks the source, task, instructions and worker settings before offering it again.

**CommonJS · Built-in modules only · Node.js 22.23.2 / 24.14.0 · MIT**

## When is it safe to start from an old draft?

A worker has already described a file that exports `1`. Repeat the request while the draft is current and `hit` is true, but `accepted` stays false. Edit the file to export `2` and the old description no longer qualifies.

- **Repeat a file review** — When two tasks ask the same question about unchanged code, retrieve the saved draft and spend the next review checking its claims.
- **Retire stale drafts** — Change a reviewer instruction or expire a draft after a set time. Old results stop qualifying even if the source looks familiar.

> [!TIP]
> Run `node examples/demo.cjs` and look for `needsFreshReview`. The [demo](examples/demo.cjs) shows the original request and saved draft side by side.

Use this for read-only tasks with fixed inputs. Your application stores the draft and supplies current files and an independent review.

## Use it when

Avoiding repeated read-only draft work when contracts and source bytes match.

The library runs locally with the Node.js versions listed above. No model account or background service is required.

## Start locally

```sh
npm test
npm run demo
npm run verify
```

```js
const { buildFingerprint, admitCandidate, decideReuse } = require('./');
```

See the [working demo](examples/demo.cjs) and [complete test fixtures](test/index.test.cjs) for exact request shapes. The demo uses public synthetic input; its numbers are examples, not product-performance measurements.

## Flow

```mermaid
flowchart LR
  A["Bind exact inputs"] --> B["Recheck persisted bytes"] --> C["Return a draft"]
```

| Contract | Visible result | Host responsibility |
| --- | --- | --- |
| Explicit inputs and limits | Bounded output and named gaps | Choose authorized source and task scope |
| Exact bytes or observed values | Provenance or explicit unknowns | Collect trustworthy evidence |
| Candidate result | A reviewable draft or diagnostic | Perform current checks and final review |

## Limits

Receipt integrity is not authenticated authorship. Reuse always needs fresh task review. Dynamic work is excluded. Prior verified artifacts require the configured Astra Ultra receipt shape; unreviewed candidates still remain drafts. The caller owns persistence and a stable source tree.

No quality multiplier or general token/cost reduction is established here. Keep failed attempts and missing usage in any comparison. These modules neither train model weights nor replace governing controls.

## Inventory and verification

[FILES.json](FILES.json) lists exact exported files and SHA-256 hashes; it excludes itself from its own hash set. [SOURCE-MANIFEST.json](SOURCE-MANIFEST.json) records the original code inputs by portable name and hash. [LOCAL-VERIFICATION.json](LOCAL-VERIFICATION.json) records actual local test counts, runtime and demo status. CI covers the declared Node versions on Linux and Windows; configured jobs are not claimed as already executed.

Original code and its bundled local dependencies use the [MIT license](LICENSE). Preserve that notice when adapting the package. No third-party npm code is bundled.
