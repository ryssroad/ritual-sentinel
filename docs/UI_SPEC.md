# Ritual Sentinel UI Spec

## Product promise

The UI must tell one story:

```text
Scheduler Wake → HTTP Evidence → Evidence Sealed → Oracle Question → LLM Diagnosis → Receipt Proof
```

Do not design a cockpit. Do not create a dense monitoring dashboard. The first screen should make a visitor understand one Ritual-native loop in under one minute.

Primary tagline:

> Ask the Oracle. Verify the receipt.

House line:

> The Sentinel watches. The Oracle explains. The receipt remembers.

## Visual direction

Mood: dark, technical, ritual-terminal, but fact-grounded.

The project should feel like opening a black box after a Ritual execution, not operating a spacecraft.

### Principles

- One central trace beats many status cards.
- Proof details are developer candy, but belong in a drawer/panel.
- Every mystical label must map to a concrete technical fact.
- Avoid generic AI SaaS aesthetics.
- Avoid fake mysticism unsupported by evidence.

### Color semantics

Use Ritual-inspired semantics:

| Meaning | Color direction | Usage |
|---|---|---|
| Verified / success / TEE | green | settled steps, verified callback, valid evidence |
| Oracle / AI / LLM | pink | LLM diagnosis, Oracle answer, AI output borders |
| Scheduler / pending / caution | gold | heartbeat, waiting states, scheduled wake |
| Failure / critical | red | failed precompile, invalid proof, expired job |
| Data / block / hash emphasis | lime | block numbers, report ids, hashes |
| Historical / inactive | gray | stale reports, disabled detail text |

Recommended tokens:

```css
--bg-void: #030405;
--bg-panel: #0B0F10;
--bg-elevated: #111827;
--bg-surface: #1F2937;
--ritual-green: #19D184;
--ritual-lime: #BFFF00;
--ritual-pink: #FF1DCE;
--ritual-gold: #FACC15;
--ritual-red: #EF4444;
--text-primary: #F3F4F6;
--text-body: #D1D5DB;
--text-muted: #9CA3AF;
--text-dim: #6B7280;
--border-dim: #263238;
--border-strong: #374151;
```

### Typography

Recommended:

- Display: Archivo Black / Archivo
- Body/UI: Barlow
- Mono: JetBrains Mono

Usage:

- display headings: Archivo Black or Archivo 700;
- UI body: Barlow;
- hex, tx hash, evidence keys, calldata, block numbers: JetBrains Mono;
- Oracle answer: readable body text with pink top/accent border, not a chat bubble farm.

## App structure

MVP routes:

```text
/
/report/:reportId
/proof/:txHash
```

Optional later routes:

```text
/oracle/:diagnosisId
/debug
```

## Homepage

### Goal

Visitor should understand the loop without reading docs.

### Hero

Headline:

```text
Ritual Sentinel is awake.
```

Subline:

```text
A contract wakes through Ritual Scheduler, collects evidence through Ritual execution, and asks an LLM precompile to explain the resulting trace.
```

Primary CTA:

```text
Ask the Oracle about this report
```

Secondary CTA:

```text
Open proof drawer
```

Support copy:

```text
No user data. No private targets. A public Ritual-native witness.
```

### Main trace

The central visual is a single vertical or horizontal trace.

```text
Scheduler Wake
   ↓
HTTP Evidence
   ↓
Evidence Sealed
   ↓
Oracle Question
   ↓
LLM Diagnosis
   ↓
Receipt Proof
```

Each step shows:

- step title;
- tiny status badge;
- timestamp/block if available;
- tx/event link where relevant;
- short one-line explanation.

Do not show a first-screen grid of green status boxes.

### Trace step copy

#### Scheduler Wake

Status copy:

```text
The Sentinel woke without an external keeper.
```

Fields:

- last heartbeat block;
- execution index;
- Scheduler address verification;
- event/tx link.

#### HTTP Evidence

Status copy:

```text
Evidence was collected through Ritual HTTP precompile 0x0801.
```

Fields:

- HTTP status;
- chain id result;
- observed block;
- positive control status;
- negative control status.

#### Evidence Sealed

Status copy:

```text
The evidence was sealed as a compact on-chain report.
```

Fields:

- report id;
- evidence hash;
- observed block;
- summary status.

#### Oracle Question

Status copy:

```text
The Oracle only answers questions bound to this sealed report.
```

Fields:

- selected template question;
- question scope;
- relayer/wallet mode.

#### LLM Diagnosis

Status copy:

```text
Ritual LLM precompile 0x0802 explained the report.
```

Fields:

- diagnosis id;
- status;
- confidence;
- model;
- executor if known.

#### Receipt Proof

Status copy:

```text
The answer is tied to a Ritual execution artifact.
```

Fields:

- tx hash;
- precompile address;
- decoded `spcCalls` status;
- evidence hash;
- diagnosis hash.

## Ask the Oracle interaction

This is the main interaction. It must not become a free-form public chatbot.

### Default template buttons

Use evidence-bound question templates:

```text
Explain what happened in this Ritual report.
Is the Sentinel healthy?
Why is this receipt Ritual-specific?
Compare this report with the previous one.
What evidence supports this diagnosis?
```

Optional advanced input:

```text
Ask your own evidence-bound question.
```

If unsupported, Oracle should return `OUT_OF_SCOPE` or `UNKNOWN`, not hallucinate.

### Loading state

Show explicit stages:

```text
GATHERING EVIDENCE
  ✓ Reading sealed report
  ✓ Loading Scheduler heartbeat
  ✓ Checking evidence hash
  ✓ Preparing bounded Oracle question

SUMMONING ORACLE
  ◇ Encoding LLM precompile request
  ◉ Awaiting executor commitment
  ⟳ TEE executor processing
  ◈ Decoding spcCalls
  ✓ Publishing diagnosis
```

### Oracle result card

Required sections:

- status;
- confidence;
- observed facts;
- hypotheses;
- why Ritual-specific;
- recommended next step;
- provenance.

Render observed facts as cited rows:

```text
Fact: RitualWallet code was non-empty.
Evidence: http.positiveControl.codePresent
```

Do not include a field called `ritualWow`. The artifact should create the wow.

## Proof drawer

The proof drawer is for builders. It should be available from homepage and report pages.

Show:

- tx hash;
- report id;
- diagnosis id;
- precompile address;
- executor address / identity where available;
- evidence hash;
- diagnosis hash;
- decoded `spcCalls` summary;
- callback verification where applicable;
- raw receipt toggle;
- copy buttons for hashes and tx links.

Plain-language explainer:

```text
This answer is tied to a Ritual execution artifact. The frontend did not simply paste an API response.
```

Keep raw ABI dumps collapsed by default.

## Report page

Route:

```text
/report/:reportId
```

Purpose: shareable public artifact.

Sections:

1. report title/status;
2. Oracle answer;
3. evidence table;
4. central trace mini-view;
5. proof/provenance links;
6. copy/share button.

Report page should be understandable without wallet connection.

## Proof page

Route:

```text
/proof/:txHash
```

Purpose: developer verification view.

Sections:

1. tx summary;
2. precompile call summary;
3. decoded `spcCalls`;
4. related report/diagnosis links;
5. raw receipt JSON toggle.

## Component inventory

Suggested components:

```text
AppShell
HeroStatement
SentinelTrace
TraceStep
StatusBadge
TimestampBlock
HashLink
AskOraclePanel
OracleQuestionTemplates
OracleLoadingTrace
OracleAnswerCard
ObservedFactList
HypothesisList
ProofDrawer
DecodedSpcCallsPanel
EvidenceTable
ReportSummaryCard
ShareReportButton
RawJsonToggle
```

## Empty / fallback states

### No report yet

```text
The Sentinel has not sealed its first report yet.
Wait for the Scheduler heartbeat or invoke evidence collection manually.
```

### Oracle not invoked yet

```text
The Sentinel is watching. The Oracle has not spoken for this report yet.
Ask an evidence-bound question to generate a receipt-backed explanation.
```

### No wallet

```text
Read-only mode is active.
Connect a wallet or use sponsored demo mode to ask the Oracle.
```

### Sponsored quota exhausted

```text
Sponsored Oracle calls are temporarily exhausted.
You can still verify existing reports or connect a wallet to submit your own evidence-bound question.
```

## Accessibility and UX constraints

- Never rely on color alone; pair status colors with icons/text.
- Use readable contrast on dark panels.
- Keep raw hashes copyable and truncated by default.
- Keep primary CTA visible above the fold.
- Avoid auto-playing sound or aggressive motion.
- Prefer subtle pulse/glow for active states.
- Do not animate CTA buttons with bounce.

## Anti-pattern checklist

Avoid:

- first-screen dense status grid;
- purple/blue generic AI gradient hero;
- a chatbot panel as the main layout;
- uncited Oracle claims;
- hidden provenance;
- fake magical copy with no technical backing;
- raw ABI dumps above the fold;
- pretending walletless on-chain inference is free.
