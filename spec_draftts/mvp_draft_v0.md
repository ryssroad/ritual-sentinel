# Ritual Sentinel — MVP Final Cut

## Core thesis

Ritual Sentinel is not a dashboard.

It is a public, self-referential demo of Ritual Chain execution primitives:

**the chain wakes itself, observes itself, seals evidence, and lets an Oracle explain what happened with a verifiable on-chain receipt.**

The goal is not to prove that an LLM can answer a question. Everyone has seen that.

The goal is to make a visitor feel this:

> This was not a frontend calling an AI API.
> This was Ritual using Ritual to explain Ritual.

If this does not produce a small “wait, that is actually different” reaction from Ritual-native engineers, adding ten more status cards will not fix it.

---

## What we are building

A small public application that demonstrates one complete Ritual-native loop:

1. **Scheduler wakes the Sentinel**

   * Native Ritual Scheduler calls the contract.
   * No cron.
   * No keeper.
   * No external bot as the main heartbeat.

2. **Sentinel collects evidence**

   * Contract initiates an HTTP precompile call.
   * The HTTP call gathers minimal public evidence about Ritual Chain state.
   * The result is tied to a Ritual execution path, not silently fetched by the frontend.

3. **Evidence is sealed**

   * Store compact on-chain state.
   * Emit events.
   * Keep hashes and short summaries, not huge blobs.

4. **Visitor asks the Oracle**

   * The main interaction is not a dashboard.
   * The visitor asks an evidence-bound question about the latest report / receipt / trace.
   * The LLM precompile explains what happened.

5. **The answer has a receipt**

   * UI shows tx hash.
   * UI decodes `spcCalls` where applicable.
   * UI shows precompile address, executor/provenance data, evidence hash, report hash.
   * The result is shareable as a public report page.

Tagline:

> **Ask the Oracle. Verify the receipt.**

Alternative house-style line:

> **The Sentinel watches. The Oracle explains. The receipt remembers.**

---

## What the MVP is not

This is not:

* a Grafana clone;
* a generic uptime dashboard;
* a multi-user monitoring SaaS;
* a free public chatbot;
* an LLM faucet;
* a full Ritual infra explorer;
* a production alerting system;
* an attempt to monitor every Ritual internal primitive on the first screen.

If a feature makes the page look like a cockpit, hide it or cut it.

If a feature does not strengthen the loop `Scheduler → HTTP evidence → sealed report → Oracle explanation → receipt proof`, it does not belong in MVP.

---

## Main product shape

The homepage should tell one story, not expose twenty subsystems.

### Hero state

Main headline:

> **Ritual Sentinel is awake.**

Subline:

> A contract wakes through Ritual Scheduler, collects evidence through Ritual execution, and asks an LLM precompile to explain the resulting trace.

Primary CTA:

> **Ask the Oracle about this report**

Secondary CTA:

> **Open proof drawer**

### Main visual

A single vertical or horizontal trace:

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

Each step has a tiny status, timestamp, and tx/event link where relevant.

No dense grid of green boxes on the first screen.

---

## MVP feature set

### 1. Scheduler heartbeat

Keep it. Make it emotionally central.

This is one of the cleanest Ritual WOW primitives because most EVM developers understand the pain of keepers, cron jobs, Gelato-style infra, and bots.

Show:

* last heartbeat time;
* last execution index;
* next expected heartbeat if available;
* whether the callback came from the Scheduler address;
* tx/event link.

UX copy:

> The Sentinel woke without an external keeper.

Do not bury this as a status tile.

---

### 2. Minimal HTTP evidence collection

Keep it, but keep it small.

The HTTP precompile should collect only enough evidence to prove the path works and that the evidence is sane.

Suggested MVP checks:

* `eth_chainId` equals Ritual Chain chain id;
* `eth_blockNumber` is parseable and fresh;
* `eth_getCode(RitualWallet)` is not empty;
* `eth_getCode(emptyControlAddress)` is empty as expected.

This gives you a real positive control and a real negative control.

Avoid full system-contract fleet monitoring in MVP. It is useful later, but it dilutes the first impression.

---

### 3. Evidence sealing

Keep on-chain state compact.

Store / emit:

* `reportId`;
* `evidenceHash`;
* `observedBlock`;
* `collectedAt`;
* `httpStatus`;
* `summaryStatus`;
* short bounded `evidencePreview` if cheap enough;
* tx hash and event data via indexer/UI.

Do not store large raw JSON on-chain.

The point is not data warehousing. The point is provenance.

---

### 4. Ask the Oracle — but evidence-bound

This is the main interaction.

However, do not build a generic free-form chatbot.

The Oracle should answer questions about a specific sealed evidence object, report, or Ritual execution trace.

MVP question templates:

* “Explain what happened in this Ritual report.”
* “Is the Sentinel healthy?”
* “Why is this receipt Ritual-specific?”
* “Compare this report with the previous one.”
* “What evidence supports this diagnosis?”

Optional advanced input:

> Ask your own evidence-bound question.

If the question is outside the evidence, the Oracle should say it is out of scope.

The Oracle must not answer general questions like a public chatbot.

Prompt principle:

```text
You are explaining a specific Ritual Sentinel report.
Use only the supplied evidence.
Separate observed facts from hypotheses.
Every finding must reference an evidence key.
If the answer is not supported by the evidence, return OUT_OF_SCOPE or UNKNOWN.
Do not claim network-wide outages unless directly supported.
```

---

### 5. Receipt / proof viewer

Keep this. This is the developer candy.

But it should be a drawer, panel, or second-level view — not the first thing a visitor has to parse.

Show:

* tx hash;
* precompile address;
* decoded `spcCalls` for short-running SPC path;
* executor address / identity where available;
* evidence hash;
* diagnosis hash;
* report id;
* callback verification where applicable;
* raw receipt toggle.

Plain-language explanation:

> This answer is tied to a Ritual execution artifact. The frontend did not simply paste an API response.

---

### 6. Shareable report pages

Add this if time allows. It may be more important than one more check.

Routes:

```text
/report/:reportId
/proof/:txHash
/oracle/:diagnosisId
```

A public report page should include:

* report summary;
* evidence used;
* Oracle answer;
* tx links;
* decoded proof;
* timestamp;
* share copy.

This turns the project from a local demo into a public Ritual artifact.

---

## What to hide or postpone

### Hide in proof/debug drawer

* AsyncJobTracker internals;
* sender locks;
* RitualWallet detailed accounting;
* ModelPricingRegistry checks;
* executor fleet details;
* raw ABI dumps;
* full system contract watchlist;
* all “remaining runs” calculations.

These are useful for builders but bad as first-screen content.

### Postpone to v1

* Persistent Agent mode;
* Sovereign Agent mode;
* user-defined targets;
* alerts/webhooks;
* multi-chain support;
* full historical analytics;
* custom monitoring rules;
* NFT/badge/report minting;
* complex executor reputation;
* full TEE attestation explorer;
* open-ended public Oracle chat.

---

## Contract architecture

### Contract: `RitualSentinel.sol`

Responsibilities:

* accept Scheduler callback;
* trigger HTTP evidence collection;
* store compact evidence metadata;
* expose latest report state;
* allow Oracle diagnosis over a sealed evidence hash;
* emit clear events.

Important: HTTP and LLM precompile calls must be separate async operations / separate transactions where required by Ritual execution rules.

Recommended lifecycle:

```text
scheduledHeartbeat(executionIndex)
  → records heartbeat
  → optionally initiates evidence collection

collectEvidence()
  → HTTP precompile call
  → stores evidenceHash / report metadata
  → emits EvidenceCollected(reportId, evidenceHash, ...)

diagnose(reportId, questionMode or boundedQuestion)
  → validates report exists
  → calls LLM precompile over sealed evidence
  → stores diagnosisHash / severity / short summary
  → emits DiagnosisPublished(reportId, diagnosisId, diagnosisHash, ...)
```

Do not combine HTTP and LLM into one magical mega-call.

---

## Relayer / sponsored calls

If visitors can ask the Oracle without wallet or gas, there must be a real component that sends the transaction.

Call it explicitly:

### `OracleRelayer`

Responsibilities:

* accept only evidence-bound questions;
* enforce rate limits;
* enforce template modes or strict prompt constraints;
* prevent arbitrary LLM drain;
* submit tx using funded payer / RitualWallet model;
* return tx status to frontend.

Do not pretend “walletless visitor triggers on-chain inference” happens for free.

Recommended modes:

1. **Read-only mode**

   * anyone can view reports/proofs without wallet.

2. **Sponsored demo mode**

   * limited template questions paid by Sentinel/relayer.

3. **Wallet mode**

   * advanced users can connect wallet and pay for their own Oracle calls.

This avoids becoming the organizer of a public LLM feast.

---

## Frontend architecture

### Main page

One story:

```text
Ritual Sentinel is awake

[Timeline: Scheduler → HTTP → Evidence → Oracle → Receipt]

[Ask the Oracle about this report]

[Open proof drawer]
```

### Proof drawer

For developers:

* tx receipt;
* decoded `spcCalls`;
* precompile input/output summary;
* executor/provenance fields;
* evidence hash;
* diagnosis hash;
* raw JSON toggle.

### Report page

For sharing:

* human-readable summary;
* Oracle answer;
* evidence table;
* proof links;
* copy/share button.

---

## Oracle response schema

Keep it boring and verifiable.

Suggested JSON:

```json
{
  "reportId": "uint256",
  "question": "string",
  "scope": "SUPPORTED | PARTIAL | OUT_OF_SCOPE | UNKNOWN",
  "status": "HEALTHY | DEGRADED | FAILED | UNKNOWN",
  "confidence": "LOW | MEDIUM | HIGH",
  "observedFacts": [
    {
      "fact": "string",
      "evidenceKey": "string"
    }
  ],
  "hypotheses": [
    {
      "hypothesis": "string",
      "support": "string",
      "confidence": "LOW | MEDIUM | HIGH"
    }
  ],
  "whyRitualSpecific": "string",
  "recommendedNextStep": "string"
}
```

Avoid fields like `ritualWow`. The WOW should come from the artifact, not from a JSON key saying it is wow.

---

## UX principle

The page should not say:

> Here are 17 things we monitor.

It should say:

> Here is one thing that happened on Ritual. Ask the Oracle to explain it. Then verify the receipt.

The UI should feel like opening a black box after a ritual execution, not like operating a spacecraft.

---

## MVP acceptance criteria

The MVP succeeds if a developer can do this in under one minute:

1. Open the app.
2. See that the Sentinel woke through Scheduler.
3. See the latest evidence report.
4. Ask one Oracle question.
5. Receive an LLM answer tied to that report.
6. Open the proof drawer.
7. See tx hash, precompile address, decoded `spcCalls`, evidence hash, and diagnosis hash.
8. Share a report/proof link.

If the user cannot understand the loop in one minute, the MVP has too much UI or the wrong hero interaction.

---

## Final MVP cut

Build this:

* Scheduler heartbeat as the living pulse.
* Minimal HTTP evidence canary.
* Evidence hash and compact report state.
* Evidence-bound Oracle question.
* LLM precompile diagnosis.
* Decoded receipt/proof drawer.
* Shareable report page if possible.

Do not build this yet:

* generic monitoring dashboard;
* generic chatbot;
* full Ritual system-contract observability;
* complex pricing/wallet internals on the main screen;
* persistent/sovereign agent mode;
* production alerts.

---

## One-sentence pitch

**Ritual Sentinel is a public on-chain witness: it watches Ritual through Ritual, asks Ritual’s Oracle to explain the evidence, and lets anyone verify the receipt.**

## Slightly sharper pitch

**Not a dashboard. A receipt-backed Oracle for Ritual execution traces.**

## House-style pitch

**The Sentinel watches. The Oracle explains. The receipt remembers.**
