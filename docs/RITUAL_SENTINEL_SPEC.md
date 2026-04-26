# Ritual Sentinel Specification

## One-liner

**Ritual Sentinel is a public synthetic canary for Ritual Chain. It monitors Ritual's own execution primitives, then generates on-demand oracle reports that explain what the observer is looking at.**

> The Sentinel watches cheaply. The Oracle speaks when summoned.

## Product framing

Ritual Sentinel should not feel like another `curl` + cron + Grafana dashboard. The interesting contribution is to make Ritual's own primitives visible and explainable:

- contracts can fetch external state via the HTTP precompile;
- contracts can ask an LLM precompile to reason over evidence;
- async jobs pass through executors, TEE settlement, and `spcCalls`;
- Scheduler can keep public canaries alive;
- a public report can be emitted with on-chain provenance.

The MVP is intentionally public and hardcoded. It avoids user data, custom private targets, auth, notifications, and SaaS storage.

## Core modes

### 1. Idle Mode: Sentinel Surface

Idle mode is cheap and mostly read-only. It displays public state, recent events, and synthetic canary health without constantly invoking expensive LLM/precompile flows.

Idle mode shows:

- latest block and chain liveness;
- Scheduler heartbeat freshness;
- last HTTP precompile canary;
- last LLM canary/report status;
- core Ritual system contract presence;
- HTTP/LLM executor availability;
- Sentinel RitualWallet funding/lock state;
- recent canary/report history;
- semi-mystical graph/state-machine UI over real technical data.

The UX should communicate: **the Sentinel is watching**.

### 2. Active Report Mode: Oracle Report

When the user presses a button such as **Invoke Sentinel Report**, **Ask the Oracle**, or **Generate Field Report**, the system gathers public chain evidence and invokes a stronger explanation flow.

Active report flow:

1. gather public chain/context evidence;
2. read Sentinel contract state;
3. fetch recent Scheduler/canary/report events;
4. decode recent `spcCalls` when available;
5. compare current state with previous reports;
6. invoke Ritual LLM precompile `0x0802` with compact evidence;
7. publish a human-readable diagnosis with provenance.

The UX should communicate: **the Oracle speaks when summoned**.

## Non-goals for MVP

Do not build these in v0:

- user accounts;
- user-defined private targets;
- multi-tenant dashboards;
- alerting/webhooks;
- private data storage;
- Persistent Agent / Sovereign Agent flows;
- production-grade backend indexer;
- general-purpose monitoring product.

These are future extensions, not MVP requirements.

## Hardcoded diagnostic ritual

The MVP should monitor a hardcoded public ritual rather than arbitrary endpoints.

Suggested ritual name:

```text
RITUAL_SENTINEL_SYSTEM_HEALTH
```

It is a public synthetic canary for Ritual Chain execution primitives.

## Monitored primitives and signals

### 1. Chain liveness

Signals:

- current block number;
- block timestamp;
- blocks advanced since previous report;
- rough block-time estimate;
- stalled / slow / normal classification.

Purpose: baseline chain health. Useful but not sufficient by itself.

### 2. Core system contract code presence

Monitor known core Ritual addresses and confirm non-empty code.

Initial watchlist:

| Name | Address |
|---|---|
| RitualWallet | `0x532F0dF0896F353d8C3DD8cc134e8129DA2a3948` |
| AsyncJobTracker | `0xC069FFCa0389f44eCA2C626e55491b0ab045AEF5` |
| TEEServiceRegistry | `0x9644e8562cE0Fe12b4deeC4163c064A8862Bf47F` |
| Scheduler | `0x56e776BAE2DD60664b69Bd5F865F1180ffB7D58B` |
| SecretsAccessControl | `0xf9BF1BC8A3e79B9EBeD0fa2Db70D0513fecE32FD` |
| ModelPricingRegistry | `0x7A85F48b971ceBb75491b61abe279728F4c4384f` |
| SovereignAgentFactory | `0x9dC4C054e53bCc4Ce0A0Ff09E890A7a8e817f304` |
| PersistentAgentFactory | `0xD4AA9D55215dc8149Af57605e70921Ea16b73591` |

Purpose: verify the frontend/backend is pointed at the expected network and core deployments are present.

### 3. TEE executor availability

Monitor `TEEServiceRegistry` for executor availability.

MVP capabilities:

- HTTP_CALL capability;
- LLM capability.

Signals:

- registry/index usable;
- HTTP executor found;
- LLM executor found;
- selected executor address non-zero;
- public key/capability metadata readable where available.

Why it matters: RPC may be healthy while Ritual dApps relying on async precompiles are degraded because no executor is available.

### 4. ModelPricingRegistry / model availability

Monitor the LLM model expected by the canary.

Initial model:

```text
zai-org/GLM-4.7-FP8
```

Signals:

- model exists/available;
- pricing/metadata can be read;
- selected model matches LLM canary config.

Why it matters: LLM executor health and model availability are separate failure modes.

### 5. Sentinel RitualWallet state

The Sentinel should monitor its own ability to continue operating.

Signals:

- RitualWallet balance for Sentinel contract/address;
- lock-until block;
- estimated runs remaining;
- low-funds / lock-expiring warnings.

Why it matters: if the Sentinel cannot pay for async jobs, scheduled canaries become stale.

### 6. Scheduler heartbeat canary

Synthetic canary: Scheduler periodically calls Sentinel.

Conceptual callback:

```solidity
function scheduledHeartbeat(uint256 executionIndex) external {
    require(msg.sender == SCHEDULER, "only scheduler");
    schedulerHeartbeatCount++;
    lastSchedulerExecutionBlock = block.number;
    emit SchedulerHeartbeat(executionIndex, block.number);
}
```

Signals:

- active schedule exists;
- heartbeat count increases;
- last heartbeat block;
- blocks since last heartbeat;
- missed or delayed executions.

Why it matters: this checks the Scheduler as a live Ritual primitive, not just contract code presence.

### 7. HTTP precompile canary

Synthetic canary: call HTTP precompile `0x0801` with a JSON-RPC batch to collect evidence from the Ritual RPC endpoint.

Suggested batch includes:

- `eth_blockNumber`;
- `eth_getCode` for core system contracts;
- negative control `eth_getCode` for an intentionally empty address.

Signals:

- HTTP precompile accepted request;
- TEE executor settled result;
- receipt contains decodable `spcCalls`;
- HTTP status is 200;
- JSON-RPC batch is parseable;
- core contract code checks are non-empty;
- negative control returns `0x`.

Why it matters: this validates builder simulation, async commitment, TEE execution, fulfilled replay, receipt extension, and ABI decoding.

### 8. LLM precompile canary / Oracle diagnosis

Synthetic canary: call LLM precompile `0x0802` with current evidence and previous-report context.

Signals:

- LLM precompile accepted request;
- LLM executor settled;
- `hasError == false`;
- model returned parseable structured JSON;
- diagnosis was stored/emitted;
- diagnosis references real evidence.

Why it matters: this checks the AI reasoning path separately from HTTP execution.

### 9. AsyncJobTracker / sender lock state

Monitor Sentinel's async job continuity.

Signals:

- pending job for Sentinel sender;
- last job status;
- expired/stuck jobs;
- recent `JobAdded` / `JobRemoved` events.

Why it matters: a stuck sender lock can block further async work.

### 10. `spcCalls` receipt path

The frontend/indexer should display the receipt extension for recent canary transactions.

Signals:

- receipt contains `spcCalls`;
- `spcCalls.length > 0`;
- precompile input/output is decodable;
- decoded output matches expected canary.

Why it matters: `spcCalls` is one of the most Ritual-specific provenance artifacts.

## Severity examples

### OK

- Scheduler heartbeat is fresh;
- HTTP canary settled successfully;
- LLM report parsed successfully;
- core contracts present;
- HTTP and LLM executors available;
- Sentinel is funded.

### WARN

- LLM executor unavailable while HTTP executor is available;
- Sentinel RitualWallet lock expires soon;
- Scheduler heartbeat delayed beyond expected interval;
- model registry lookup failed;
- HTTP precompile succeeded but one JSON-RPC response is malformed;
- block production slower than recent history.

### CRITICAL

- HTTP precompile canary failed or expired;
- LLM precompile canary failed or expired;
- Scheduler missed multiple expected heartbeats;
- core system contract code missing;
- no valid HTTP executors available;
- no valid LLM executors available;
- Sentinel sender stuck with pending async job for too long.

## Suggested contract surface

Working name:

```solidity
RitualSentinel.sol
```

Conceptual functions:

```solidity
function scheduledHeartbeat(uint256 executionIndex) external;
function collectEvidence(address httpExecutor) external returns (uint256 reportId);
function diagnose(uint256 reportId, address llmExecutor, string calldata compactContext) external;
function latestReportId() external view returns (uint256);
function getReport(uint256 reportId) external view returns (SentinelReport memory);
```

Conceptual report shape:

```solidity
enum Severity { UNKNOWN, OK, WARN, CRITICAL }

struct SentinelReport {
    uint256 reportId;
    uint256 blockNumber;
    bytes32 evidenceHash;
    bytes32 diagnosisHash;
    Severity severity;
    uint8 confidence;
    string summary;
    uint256 createdAt;
}
```

Events:

```solidity
event SchedulerHeartbeat(uint256 indexed executionIndex, uint256 indexed blockNumber);

event EvidenceCollected(
    uint256 indexed reportId,
    bytes32 evidenceHash,
    uint256 observedBlock,
    bool httpOk,
    bool systemContractsOk,
    bool schedulerOk,
    bool executorsOk,
    string evidencePreview
);

event DiagnosisPublished(
    uint256 indexed reportId,
    Severity severity,
    uint8 confidence,
    bytes32 diagnosisHash,
    string summary,
    string recommendedAction
);
```

## Frontend UX direction

Visual direction: dark, technical, ritual-terminal, but fact-grounded.

Use Ritual-inspired semantics:

- green = verified / success / TEE;
- pink = AI / LLM / oracle output;
- gold = Scheduler / pending / caution;
- red = failed / critical;
- lime = high-signal data;
- gray = inactive / historical.

Avoid generic AI SaaS tropes: no pastel cards, generic blue/purple gradient hero, bouncy animations, or decorative fake mysticism.

### Idle dashboard

The main page should show:

```text
RITUAL SENTINEL
Public synthetic canary for Ritual Chain

Latest Sentinel State
- Scheduler heartbeat
- HTTP precompile canary
- LLM oracle status
- TEE executors
- Core contracts
- Sentinel wallet

[ Invoke Sentinel Report ]
```

### Active report flow

The loading sequence should be explicit:

```text
GATHERING EVIDENCE
  ✓ Reading Sentinel state
  ✓ Fetching recent Scheduler heartbeats
  ✓ Decoding HTTP canary receipt
  ✓ Checking executor availability

SUMMONING ORACLE
  ◇ Encoding LLM precompile request
  ◉ Awaiting executor commitment
  ⟳ TEE executor processing
  ◈ Decoding spcCalls
  ✓ Publishing Sentinel report
```

### Final report card

Report should include:

- severity;
- confidence;
- "what you are looking at" explanation;
- findings;
- why it matters;
- recommended actions;
- provenance.

Provenance fields:

- context hash;
- LLM precompile address `0x0802`;
- executor;
- tx hash;
- decoded `spcCalls` status;
- model.

## Report prompt sketch

```text
You are Ritual Sentinel, a public diagnostic oracle for Ritual Chain.

Explain what the observer is looking at and diagnose the current state.

The dashboard is not a generic uptime monitor. It observes Ritual execution primitives:
Scheduler heartbeat, HTTP precompile 0x0801, LLM precompile 0x0802,
TEE executor availability, system contracts, spcCalls, and public report continuity.

Given the following evidence, produce a concise public field report.

Return strict JSON:
{
  "title": "...",
  "severity": "OK" | "WARN" | "CRITICAL",
  "confidence": 0-100,
  "explainLikeBuilder": "...",
  "findings": ["..."],
  "whyThisMatters": ["..."],
  "recommendedActions": ["..."],
  "ritualWow": "..."
}
```

## MVP acceptance criteria

The MVP is credible when:

1. a public repo documents the concept and architecture;
2. a `RitualSentinel` contract can be deployed to Ritual testnet;
3. the Sentinel has at least one hardcoded diagnostic ritual;
4. Scheduler heartbeat is visible;
5. HTTP precompile canary is visible;
6. LLM report invocation is visible;
7. frontend can show idle metrics without wallet connection;
8. frontend can invoke or guide a user through active report generation;
9. report provenance includes tx/executor/precompile/`spcCalls` data;
10. README clearly states no user data / public demo mode.

## Future roadmap

After MVP:

- richer event indexer;
- custom public canary bundles;
- private/user targets;
- alerting;
- Persistent Sentinel Agent via `0x0820`;
- Sovereign deep-diagnosis jobs via `0x080C`;
- shareable report pages;
- GitHub/Discord/Twitter public incident posts.
