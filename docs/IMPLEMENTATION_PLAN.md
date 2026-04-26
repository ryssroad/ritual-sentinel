# Ritual Sentinel MVP Implementation Plan

> **For coding agents:** implement this plan task-by-task. Keep the MVP narrow. Do not expand into a generic monitoring dashboard.

**Goal:** Build a public Ritual-native MVP that demonstrates one loop: Scheduler wake, HTTP evidence, sealed report, evidence-bound Oracle answer, and receipt proof.

**Architecture:** Start with a monorepo containing a frontend app and a contracts package. The first implementation may use mocked/static data for UI while contracts are built, but the data model must match the intended on-chain events. Implement proof/receipt surfaces early so the UI never becomes a generic dashboard.

**Tech Stack Recommendation:**

- Frontend: Next.js + TypeScript + Tailwind + viem/wagmi.
- Contracts: Foundry or Hardhat. Prefer Foundry if no team preference exists.
- Chain interaction: viem for reads, wagmi for wallet UX.
- Runtime data: direct RPC reads first; optional tiny read-only indexer later.

---

## Phase 0: Repository scaffold

### Task 0.1: Create project structure

**Objective:** Establish a clear monorepo layout without implementing business logic.

**Files:**

- Create: `apps/web/`
- Create: `packages/contracts/`
- Create: `packages/shared/`
- Create: `docs/ARCHITECTURE.md`

**Expected structure:**

```text
apps/
  web/
packages/
  contracts/
  shared/
docs/
  MVP_SPEC.md
  UI_SPEC.md
  TECHNICAL_NOTES.md
  IMPLEMENTATION_PLAN.md
  ARCHITECTURE.md
```

**Verification:**

```bash
git status --short
```

Expected: new scaffold files only.

---

## Phase 1: Frontend story shell

### Task 1.1: Build static homepage with central trace

**Objective:** Make the first screen tell the loop before any chain integration.

**Files:**

- Create/modify: `apps/web/app/page.tsx`
- Create: `apps/web/components/SentinelTrace.tsx`
- Create: `apps/web/components/TraceStep.tsx`
- Create: `apps/web/components/StatusBadge.tsx`

**Requirements:**

- Headline: `Ritual Sentinel is awake.`
- Subline from `docs/UI_SPEC.md`.
- Primary CTA: `Ask the Oracle about this report`.
- Secondary CTA: `Open proof drawer`.
- Render exactly six trace steps:
  1. Scheduler Wake
  2. HTTP Evidence
  3. Evidence Sealed
  4. Oracle Question
  5. LLM Diagnosis
  6. Receipt Proof

**Verification:**

- Page does not show a grid of generic status cards.
- The loop is understandable above the fold.

### Task 1.2: Add proof drawer UI

**Objective:** Provide developer proof details without cluttering the hero.

**Files:**

- Create: `apps/web/components/ProofDrawer.tsx`
- Create: `apps/web/components/DecodedSpcCallsPanel.tsx`
- Create: `apps/web/components/RawJsonToggle.tsx`

**Requirements:**

Proof drawer displays placeholders or mock data for:

- tx hash;
- report id;
- diagnosis id;
- precompile address;
- executor address;
- evidence hash;
- diagnosis hash;
- decoded `spcCalls` summary;
- raw receipt toggle.

**Verification:**

- Proof drawer is closed by default.
- Proof data is visible only after opening drawer/panel.

### Task 1.3: Add Ask Oracle panel

**Objective:** Make the main interaction evidence-bound, not chatbot-like.

**Files:**

- Create: `apps/web/components/AskOraclePanel.tsx`
- Create: `apps/web/components/OracleQuestionTemplates.tsx`
- Create: `apps/web/components/OracleAnswerCard.tsx`

**Requirements:**

Template buttons:

- Explain what happened in this Ritual report.
- Is the Sentinel healthy?
- Why is this receipt Ritual-specific?
- Compare this report with the previous one.
- What evidence supports this diagnosis?

Show out-of-scope helper text for custom questions.

**Verification:**

- UI does not present itself as a general chatbot.
- Each displayed answer section supports evidence citations.

### Task 1.4: Add report and proof routes

**Objective:** Support shareable public artifacts.

**Files:**

- Create: `apps/web/app/report/[reportId]/page.tsx`
- Create: `apps/web/app/proof/[txHash]/page.tsx`
- Create: `apps/web/components/ReportSummaryCard.tsx`
- Create: `apps/web/components/EvidenceTable.tsx`

**Requirements:**

- `/report/:reportId` shows report summary, Oracle answer, evidence table, trace mini-view, proof links.
- `/proof/:txHash` shows transaction/proof data and raw receipt toggle.
- Both routes work with mock data first.

**Verification:**

- Report pages are readable without wallet connection.

---

## Phase 2: Shared data model

### Task 2.1: Define Sentinel types

**Objective:** Keep frontend, indexer, and contracts aligned around the same concepts.

**Files:**

- Create: `packages/shared/src/types.ts`

**Types to define:**

```ts
export type TraceStepId =
  | 'scheduler_wake'
  | 'http_evidence'
  | 'evidence_sealed'
  | 'oracle_question'
  | 'llm_diagnosis'
  | 'receipt_proof';

export type SentinelStatus = 'PENDING' | 'OK' | 'WARN' | 'FAILED' | 'UNKNOWN';

export interface SentinelReport {
  reportId: string;
  evidenceHash: `0x${string}`;
  diagnosisHash?: `0x${string}`;
  observedBlock: string;
  collectedAt: string;
  httpStatus?: number;
  summaryStatus: SentinelStatus;
  evidencePreview?: string;
}

export interface OracleAnswer {
  reportId: string;
  question: string;
  scope: 'SUPPORTED' | 'PARTIAL' | 'OUT_OF_SCOPE' | 'UNKNOWN';
  status: 'HEALTHY' | 'DEGRADED' | 'FAILED' | 'UNKNOWN';
  confidence: 'LOW' | 'MEDIUM' | 'HIGH';
  observedFacts: { fact: string; evidenceKey: string }[];
  hypotheses: { hypothesis: string; support: string; confidence: 'LOW' | 'MEDIUM' | 'HIGH' }[];
  whyRitualSpecific: string;
  recommendedNextStep: string;
}
```

**Verification:**

- Frontend mock data imports these types.

### Task 2.2: Replace inline mock data with typed fixture

**Objective:** Make it easy to swap mock data for on-chain/indexed data later.

**Files:**

- Create: `apps/web/lib/mockSentinelData.ts`
- Modify: homepage/report/proof components to consume typed fixture.

**Verification:**

- No component owns large inline mock objects.

---

## Phase 3: Contract MVP

### Task 3.1: Scaffold `RitualSentinel.sol`

**Objective:** Create the core contract with events and compact report state.

**Files:**

- Create: `packages/contracts/src/RitualSentinel.sol`
- Create: `packages/contracts/test/RitualSentinel.t.sol` or equivalent.

**Contract responsibilities:**

- accept Scheduler callback;
- record heartbeat;
- store compact evidence metadata;
- expose latest report state;
- emit clear events.

**Required events:**

```solidity
event SchedulerHeartbeat(uint256 indexed executionIndex, uint256 indexed blockNumber);
event EvidenceCollected(uint256 indexed reportId, bytes32 evidenceHash, uint256 observedBlock, uint16 httpStatus, string summaryStatus, string evidencePreview);
event DiagnosisPublished(uint256 indexed reportId, uint256 indexed diagnosisId, bytes32 diagnosisHash, string status, string summary);
```

**Verification:**

- Unit tests cover heartbeat recording and event emission.

### Task 3.2: Add minimal HTTP evidence collection path

**Objective:** Implement or stub the Ritual HTTP precompile integration according to the Ritual ABI.

**Requirements:**

HTTP evidence checks:

- `eth_chainId` equals Ritual Chain id;
- `eth_blockNumber` is parseable and fresh;
- `eth_getCode(RitualWallet)` is non-empty;
- `eth_getCode(emptyControlAddress)` is empty.

**Important:** HTTP and LLM precompile calls must be separate async operations / separate transactions where required by Ritual execution rules. Do not combine them into one mega-call.

**Verification:**

- Unit/fork tests validate evidence hash/report metadata behavior.

### Task 3.3: Add evidence-bound diagnosis path

**Objective:** Add a bounded diagnosis function for Oracle questions.

**Requirements:**

- Validate report exists.
- Accept only a template id or bounded question.
- Call LLM precompile over compact sealed evidence context.
- Store/emit diagnosis hash and short summary.

**Verification:**

- Tests reject diagnosis for missing report.
- Tests reject unsupported/free-form mode if not enabled.

---

## Phase 4: Chain integration

### Task 4.1: Add Ritual chain config

**Objective:** Configure viem/wagmi for Ritual.

**Files:**

- Create: `apps/web/lib/chains.ts`
- Create: `apps/web/lib/wagmi.ts`

**Known chain config:**

```ts
export const ritualChain = defineChain({
  id: 1979,
  name: 'Ritual',
  nativeCurrency: { name: 'RITUAL', symbol: 'RITUAL', decimals: 18 },
  rpcUrls: { default: { http: [process.env.NEXT_PUBLIC_RPC_URL ?? 'https://rpc.ritualfoundation.org'] } },
  blockExplorers: { default: { name: 'Ritual Explorer', url: 'https://explorer.ritualfoundation.org' } },
});
```

**Important wagmi pitfall:**

For contract functions that internally call async precompiles, do not use `useWriteContract` if simulation fails against precompile paths. Use `useSendTransaction` plus `encodeFunctionData`.

### Task 4.2: Read Sentinel state from contract

**Objective:** Replace mock report/proof data with contract reads where available.

**Requirements:**

- read latest report id;
- read latest report metadata;
- link tx/proof data where available;
- keep read-only mode functional without wallet.

### Task 4.3: Add Oracle invocation modes

**Objective:** Support practical ways to ask the Oracle.

Modes:

1. Read-only: view existing reports/proofs.
2. Sponsored demo: limited template questions via relayer.
3. Wallet mode: connected user pays for their own Oracle calls.

Do not imply walletless on-chain inference is free.

---

## Phase 5: Polish and verification

### Task 5.1: Add README quickstart

**Objective:** Make the repo usable by a new coding agent/developer.

Include:

- install commands;
- dev server command;
- contract test command;
- env var list;
- deployment placeholder.

### Task 5.2: Add visual QA checklist

**Objective:** Prevent regression into dashboard/cockpit UI.

Checklist:

- first screen has one central trace;
- proof details are hidden by default;
- Oracle questions are evidence-bound;
- no generic chatbot UI;
- no dense grid of status boxes above the fold;
- report/proof links are copyable;
- provenance is visible.

### Task 5.3: End-to-end MVP verification

A developer should be able to do this in under one minute:

1. Open the app.
2. See that the Sentinel woke through Scheduler.
3. See the latest evidence report.
4. Ask one Oracle question.
5. Receive an LLM answer tied to that report.
6. Open the proof drawer.
7. See tx hash, precompile address, decoded `spcCalls`, evidence hash, and diagnosis hash.
8. Share a report/proof link.

If this is not possible, the MVP has too much UI or the wrong hero interaction.
