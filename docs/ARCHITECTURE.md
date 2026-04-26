# Ritual Sentinel Architecture

This document is intentionally short. The product north star is `docs/MVP_SPEC.md`; this file captures the implementation shape for coding agents.

## System components

```text
Frontend
  ├─ public read-only report/proof UI
  ├─ Ask Oracle interaction
  └─ wallet/sponsored invocation modes

RitualSentinel contract
  ├─ Scheduler heartbeat callback
  ├─ HTTP evidence collection
  ├─ compact evidence sealing
  ├─ evidence-bound Oracle diagnosis
  └─ report/proof events

Optional OracleRelayer
  ├─ sponsored template questions
  ├─ rate limits
  ├─ transaction submission
  └─ tx status relay

Optional read-only indexer/cache
  ├─ events
  ├─ receipts
  ├─ decoded spcCalls
  └─ static/public JSON for fast frontend reads
```

## MVP loop

```text
Scheduler wakes Sentinel
  → Sentinel records heartbeat
  → Sentinel collects minimal HTTP evidence through 0x0801
  → Sentinel seals evidence hash/report metadata
  → visitor asks evidence-bound Oracle question
  → Sentinel invokes LLM precompile 0x0802
  → UI renders answer + proof drawer
```

## Evidence bundle v0

Keep it small:

```text
eth_chainId
eth_blockNumber
eth_getCode(RitualWallet)
eth_getCode(emptyControlAddress)
```

This proves:

- HTTP precompile path works;
- evidence is current and parseable;
- positive control is non-empty;
- negative control is empty;
- the report is tied to a Ritual execution artifact.

## On-chain storage principle

Store compact metadata and hashes, not raw blobs.

```text
reportId
evidenceHash
observedBlock
collectedAt
httpStatus
summaryStatus
evidencePreview bounded string
```

Raw receipts and decoded `spcCalls` can be displayed by the frontend/indexer.

## Oracle principle

The Oracle is evidence-bound:

- only answer questions about a specific report/proof/trace;
- cite evidence keys for every observed fact;
- return `OUT_OF_SCOPE` or `UNKNOWN` for unsupported questions;
- never claim network-wide outages unless directly supported.

## Frontend principle

The homepage tells one story with one trace. Debug/proof details live in drawers or second-level routes.

## Data flow options

### Read-only mode

Anyone can view existing reports and proofs without a wallet.

### Sponsored demo mode

A relayer can submit limited template Oracle questions. It must rate-limit and prevent LLM drain.

### Wallet mode

Connected users can submit their own evidence-bound Oracle calls.

## Important Ritual frontend pitfall

Any contract method that internally calls async precompiles may break with wagmi `useWriteContract` because simulation can fail on precompile paths. Use `useSendTransaction` plus `encodeFunctionData` for those methods if needed.
