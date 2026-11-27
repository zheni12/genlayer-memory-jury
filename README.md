# MemoryJury — an Internet Court jury for Collective Memory records

A GenLayer Intelligent Contract that judges disputed first-person records,
built for the **Internet Court: Partner Demo Lab** mission (GenLayer Builders
Working Group) and submitted as a **Projects** contribution (type 41).

**Partner: Collective Memory** — a community-staked layer of geo- and
time-stamped first-person records of real-world events. Its most important
records are also its most contested. This contract is the GenLayer jury for
that layer: anyone submits a record (a claim + a public evidence URL) and a
panel of GenLayer validators fetches the evidence, judges whether it
supports the record, and records the verdict on-chain.

This is Internet Court's own published live use case #3, "Adjudicating a
disputed memory" (internetcourt.org/blog/internet-court-use-cases): *"A panel
of independent AI validators, run by GenLayer, weighs the conflicting
records and produces a neutral, auditable ruling on which memories hold up
as evidence."*

## Why GenLayer is essential, not decorative

Judging whether evidence supports a claim is subjective — no plain smart
contract can do it. The verdict comes from LLM validators reaching consensus
through the equivalence principle. Exact LLM prose can never reach
consensus, so — like a price band — the verdict is coarse-grained: one word
(`SUPPORTED` / `REFUTED` / `INCONCLUSIVE`) mapped to a small integer code.
Validators must agree on the code, not on the wording.

## Live deployment (Studionet, chain 61999)

| Item | Value |
|---|---|
| Contract | `0xBF948cB1fD8Dc486D003DeEC5cDDD680700d80F9` |
| Deploy tx | `0xf793d240937272b1e075a6a16898ec2fb2e3d43f9a772a0e7f6b47074f99de43` (SUCCESS) |
| Explorer | https://explorer-studio.genlayer.com/address/0xBF948cB1fD8Dc486D003DeEC5cDDD680700d80F9 |
| Studio | https://studio.genlayer.com/?import-contract=0xBF948cB1fD8Dc486D003DeEC5cDDD680700d80F9 |
| Deployer (W1) | `0x0F3BFB89038900ad0d94EAa5085664A5D0cB90fA` |

### Verified live verdicts

| # | Record | Evidence | Verdict | Tx |
|---|---|---|---|---|
| 1 | "The Eiffel Tower is located in Paris, France." | en.wikipedia.org/wiki/Eiffel_Tower | **SUPPORTED (1)** | deploy tx above (constructor judges the default record) |
| 2 | "The Great Wall of China is located in Egypt." | en.wikipedia.org/wiki/Great_Wall_of_China | **REFUTED (2)** | `0x952adc9527e2346b0ae7a143fef2ffd54000f92dd4da3696e4679a719d7e848b` (SUCCESS) |

State after record 2: `get_record_count() = 2`, `get_supported_count() = 1`,
`get_refuted_count() = 1`, `is_supported() = false`.

## The contract — `memory_jury.py`

GenLayer v0.4.0 API (`gl.contract.Contract`, `gl.nondet.web.render`,
`gl.nondet.exec_prompt`, `gl.eq_principle.strict_eq`). Storage holds only
`gl.bigint` scalars (verdict codes + counters); claim text and evidence URLs
travel as transaction calldata, so they stay visible on the explorer.

- `__init__()` — judges the default record (Eiffel Tower / Paris) at deploy.
- `adjudicate(claim: str, evidence_url: str)` — judges any new record.
- `get_last_verdict() -> int` — 0 PENDING, 1 SUPPORTED, 2 REFUTED,
  3 INCONCLUSIVE.
- `get_record_count()`, `get_supported_count()`, `get_refuted_count()`,
  `is_supported() -> bool`.

Design notes: the jury prompt forces exactly one verdict word; the evidence
page is truncated to 4,000 chars to keep the prompt small; a verdict the
jury cannot parse defaults to INCONCLUSIVE (3), never to a false positive.

## Reproduce it — `cli.mjs`

```bash
npm install
node cli.mjs verdict                                   # read live state (no key)
node cli.mjs adjudicate "Your claim here" "https://evidence-url" --key /path/to/key
node cli.mjs demo --key /path/to/key                   # re-runs the false-record demo
```

`--contract <address>` points the CLI at your own deployment instead of the
W1 contract above. Deploys are gasless on Studionet (the fee is covered by
the Studio fee policy — see `deploy-jury.mjs`).

## Demo video

`memory-jury-demo.mp4` — 37 seconds, 1280x720. Shows the problem, the
three-step flow, both live verdicts with their transaction hashes, and the
reproduce commands. All three logos appear on the title and closing cards:
Internet Court, GenLayer, Collective Memory (official logos from
internetcourt.org and genlayer.com). The video was composed from the real
on-chain results above (frames rendered by `render_frames.py`, assembled
with ffmpeg).

## Files

| File | What it is |
|---|---|
| `memory_jury.py` | The Intelligent Contract |
| `cli.mjs` | Reproducible CLI (verdict / adjudicate / demo) |
| `deploy-jury.mjs` | Deploy script (genlayer-js, Studionet) |
| `call-jury.mjs`, `adjudicate-jury.mjs` | Low-level deploy/verify helpers |
| `memory-jury-demo.mp4` | 40-second demo video |
| `render_frames.py` | Video frame renderer (PIL) |
| `w1-jury.receipt.json`, `w1-jury-adjudicate2.receipt.json` | Full deploy/call receipts |
| `package.json` | `genlayer-js` + `viem` |

## Limitations (honest)

- The jury trusts the evidence URL: a page that itself states a falsehood
  can mislead the verdict. It judges *support by the cited evidence*, not
  ground truth.
- One-word consensus is strict: if validators disagree on the verdict word,
  the transaction reverts and must be retried — same boundary-revert
  trade-off as any consensus-on-AI-output design.
- No staking/slashing in this demo: it is the adjudication primitive, not
  the full Collective Memory staking layer.
- Studionet only (testnet). No mainnet, no real funds.

## Links

- Internet Court: https://www.internetcourt.org/
- Internet Court use cases (this integration = case #3):
  https://www.internetcourt.org/blog/internet-court-use-cases
- Collective Memory: https://collectivememory.ai/
- GenLayer docs: https://docs.genlayer.com/
- GenLayer portal (W1: pulu, GitHub zheni12): https://portal.genlayer.foundation/
