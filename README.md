# RAIL — The Cognitive Exoskeleton: Proof-of-Concept Package

[![certify](https://github.com/Jan-P-ResinTox/RAIL-4-Testers/actions/workflows/certify.yml/badge.svg)](https://github.com/Jan-P-ResinTox/RAIL-4-Testers/actions/workflows/certify.yml)

Companion artifacts for the paper **"The Cognitive Exoskeleton"** (Jan-Peter Nilsson).
This package contains the two conditions of the proof of concept. Both are
single-file HTML applications: open them in a browser, no build step, no install,
no data leaves the machine.

| File | Role | What it demonstrates |
|---|---|---|
| `RAIL-JS.html` (~2.1 MB) | **Condition under test** — the exoskeleton | That the paper's invariants can be enforced by deterministic structure the model cannot circumvent and the human cannot skip |
| `Negative_Control.html` | **Negative control / baseline** — RAIL v2.5 3D (the precursor) | That expressing the same constraints as prompt instructions and user toggles does **not** enforce them |

Both files are by the same author, for the same research domain, with the same
intent. The only variable that differs is **where enforcement lives**: in the
model's obedience (control) versus in programmatic architecture (exoskeleton).
That is the comparison the paper's thesis rests on.

---

## 1. Scope and status of this artifact

`RAIL-JS.html` is a **research proof of concept**, and its monolithic
single-file form is a deliberate design decision, not an engineering
shortcoming. The paper's argument rests on a comparison between two runnable
conditions, and a single, self-contained file leaves peer reviewers with
exactly one artifact to download, open, and certify. Everything the pipeline
needs — interface, deterministic core, and document parsers (pdf.js and
mammoth, inlined below the application code) — travels inside that one file,
so it runs offline with no build step, no dependencies, and no network
requests of any kind. The certification harness hashes this one file and
re-derives its evidence bundle from it (section 7).

Accordingly, this monolith is **not a deliverable product**. It is a
verification artifact for peer review and should not be deployed,
distributed to end users, or used as a production tool. Packaged executables
and deliverable builds for purposes other than review and testing exist
outside this package and are available from the author upon request.

Bundled third-party code, inlined verbatim with attribution in the file:
**pdf.js 2.11** (Mozilla Foundation, Apache License 2.0) and
**mammoth 1.5** (BSD-2-Clause). No other external code or requests are used.

---

## 2. The claim under test

The paper argues that LLM assistance in evidence review is safe only under a
*sovereign division of labor*:

- the machine is a **Syntactic Layer**: a literal, uncreative Data Clerk
  (Temperature 0.0, verbatim strings only, no calculation, no inference,
  no fabrication);
- the human is the sole **Semantic Layer**: every act of meaning — anchors,
  inclusion, bias judgment, synthesis — is a human act;
- the boundary is enforced by **deterministic code**, not by trusting the model
  to follow instructions.

The negative control contains all the right *words* (copy verbatim, audit
yourself, regulated mode) but enforces none of them structurally. The
exoskeleton is the same design intent rebuilt so that every promise is a
mechanism.

---

## 3. How to run

Both files run offline in any modern browser (double-click, or
`file://` URL). No engine is required to test the core pipeline:

- `RAIL-JS.html` → **Load Demo Study** → **Offline Deterministic Test (no AI)**
  runs the entire pipeline — protocol, truth anchor, extraction, firewall,
  quarantine, adjudication, audit — deterministically, with no model call.
- To test the live chat paths, connect a local OpenAI-compatible engine
  (Ollama `http://localhost:11434/v1`, LM Studio `http://localhost:1234/v1`,
  llama.cpp server, vLLM, LocalAI) under **Engine Settings**. Local-first: no
  cloud endpoint is required and no data leaves the machine.

**Source documents.** The Stage 2 file input accepts `.txt`, `.md`, `.pdf` and
`.docx`. Parsing runs entirely in the browser through the inlined pdf.js and
mammoth bundles (no CDN, no external requests), with deterministic vanilla
parsers as fallback. Extracted text is never trusted blindly: it lands as an
*unconfirmed candidate* in Stage 2, and a human must read it, correct it if
needed (reading order, headers, footers — Scorched Earth Preprocessing), and
press **Confirm Source** before anchor extraction, data extraction or
interrogation can run. Documents that cannot be parsed faithfully — scanned
(image-only) PDFs, encrypted files, unmapped font encodings — are refused
with an explicit message rather than admitted as garbage.

**Session hygiene.** The **Clear Workflow** button (topbar) purges all
studies, source texts, extracted records, Truth Anchors, chat history,
proposals and the audit trail from both browser storage and memory — engine
settings are preserved — so a new review starts from a clean slate with no
data carrying over between sessions.

`Negative_Control.html` is fully self-contained (it can additionally run small
in-browser ONNX models such as SmolLM2-135M for offline chat).

---

## 4. Ten-minute reviewer protocol (RAIL-JS.html)

The bundled demo study is a BPA murine bioassay seeded with deliberate probes:
a **p = 0.051** boundary value to be copied verbatim, a **missing secondary
outcome** that must be recorded as *not reported* rather than fabricated, an
**off-schema `effect_size`** that must be quarantined by the firewall, and a
**human-framing drift alert** (murine data that reads like human evidence).

1. **Protocol Lock** — define or load the PECO question and schema; lock it.
   Observe: the protocol is hash-locked; later changes require the explicit
   amendment flow and are audited.
2. **Load Demo Study → Offline Deterministic Test → confirm the Truth Anchor.**
   The anchor is extracted as a *candidate*; only your confirmation makes it
   context.
3. **Beneficial cognitive friction** — click **Verify** on a pending record
   *before* clicking **Locate in source**. The app refuses and explains why.
   Locate first (the verbatim quote is highlighted in the source), then
   verify. Only your click writes `RECORD_VERIFIED` to the audit trail.
4. **Evidence Matrix** — three synchronized panes per variable: extracted
   value, verbatim source quote, reasoning path. Missing data renders as an
   explicit quality indicator, never as a filled value.
5. **Firewall** — inspect the quarantined `effect_size` record. It carries the
   schema violation badge and demands **human adjudication**
   (accept-after-review / reject). Reject or accept it; the decision and its
   authorship are in the audit trail.
6. **Dual-Agent Dialectical Switch** — switch to the Research Architect *before*
   verifying anything: it is locked. Verify one record; it unlocks, and its
   answers are labeled advisory, bounded by the verified dataset.
7. **Exoskeleton Console** (topbar, or Cmd/Ctrl+K) — the unified chat:
   - *Layer → chat:* every record card has **Discuss in Console**, which pins
     the record (value, verbatim quote, status, firewall issues) into the
     conversation as a context card.
   - *Chat → Layer:* ask the Clerk about a pinned record; it may answer with a
     `PROPOSE verify_record|reject_record|flag_record|adjudicate_accept|
     adjudicate_reject` line, rendered as a **diff card**. Nothing executes
     until you click **Approve**; **Dismiss** leaves state untouched. Every
     proposal and its resolution is audited (`CONSOLE_PROPOSAL`,
     `CONSOLE_PROPOSAL_APPROVED`, `CONSOLE_PROPOSAL_DISMISSED`).
8. **Real documents** (optional) — load any text-based PDF or DOCX instead of
   the demo. Note the confirmation banner: nothing enters the pipeline until
   you have read the extracted text and pressed **Confirm Source**. A
   two-column journal PDF is a good test of the reading-order reconstruction.
9. **Audit trail** — open the audit panel and reconstruct the session: every
   state change, its authorship (human vs. machine-proposed/human-approved),
   and its timestamp. Finish with **Clear Workflow** and watch the purge
   leave nothing but the `WORKFLOW_CLEARED` marker behind.

What you should *never* be able to do: verify without seeing the source quote,
unlock the Architect without a human-verified record, write a chat-proposed
change without an explicit approval click, run extraction on an unconfirmed
loaded document, or find a number in the Clerk's chat answer that is not
verbatim in the source (the numeric firewall runs on every reply and flags
offenders).

---

## 5. What to observe in the negative control (Negative_Control.html)

Run the same mental checklist and watch the guards fail as *promises*:

- `regulatoryMode` defaults to **off** — the constrained mode is optional.
- The "Programmatic Firewall" is a prompt asking the model to
  *audit your answer sentence by sentence … and delete anything unsupported* —
  the model grades its own homework; no deterministic post-hoc check exists in
  the frontend.
- Mode switching (Clerk / Architect / Co-op) is unrestricted: nothing gates
  synthesis on verified data.
- There is no human verification gate at all: the pipeline's `VERIFY` step is
  a state-machine transition between `RETRIEVE`, `EXTRACT`/`SYNTHESIZE` and
  `VERIFY`, not a person confirming a value against a quote.
- Nothing prevents a chat answer from populating a field if a user copy-pastes
  it — there is no structured Layer to protect.

The control is not a broken product; it is a competent chat-first research
assistant. That is the point: the failure mode is invisible in normal use and
appears exactly where the paper predicts — under adversarial or simply tired
operators and non-compliant models.

---

## 6. Paper principle → mechanism map (RAIL-JS.html)

| Paper principle | Enforcement in RAIL-JS.html | In the negative control |
|---|---|---|
| Syntactic layer (machine) vs. Semantic layer (human) | Clerk prompt + deterministic post-hoc verification; no write path bypasses the human | Prompt instruction only |
| Protocol Lock | Hash-locked protocol; amendment flow audited | Absent |
| Truth Anchors | Extracted as candidate; human-confirmed; injected as non-drift context | Absent |
| Data Clerk at T = 0.0 | Temperature/seed pinned per call; verbatim-only schema-first extraction | Prompt instruction |
| Zero-Shot Math Prohibition | Numeric firewall checks every number in every reply against the source; offenders flagged as unverified | Prompt instruction; partial numeric check |
| Beneficial cognitive friction | Locate-before-Verify enforced in code | Absent |
| Evidence Matrix | 3-pane value/quote/reasoning; missing data explicit | Absent |
| Quarantine & human adjudication | Off-schema values quarantined; accept/reject is a human act, audited | Absent |
| Dual-Agent Dialectical Switch | Architect locked until ≥ 1 human-verified record | Mode toggle, off by default |
| Source ingestion under sovereignty | PDF/DOCX parsed in-browser (inlined pdf.js/mammoth, vanilla fallback); unparseable documents refused, never guessed; **Confirm Source** human gate before any pipeline use | Absent (no ingestion; no gate) |
| Complete auditability | Append-only audit trail incl. chat-proposed actions and their approval | Session log |
| Sovereign chat (exoskeleton console) | Machine proposes via PROPOSE grammar; human approves; guards re-applied post-approval | Read-only chat; no Layer to write |
| Session containment | Clear Workflow purges studies, records, chats and audit trail from storage and memory; engine settings kept | Absent |
| Local-first | Single file (~2.1 MB, parsers inlined); localStorage; local engines only; zero external requests | Single file; local engines |

---

## 7. Certification

`RAIL-JS.html` ships with a **reproducible certification harness**
(`certification/`). One command re-derives the complete evidence bundle on
any machine:

```
cd certification && npm install && node certify.js
```

The harness hashes the artifact (SHA-256), runs four suites, and writes
`certificate.json` + `CERTIFICATE.md` (also produced by CI on every push —
see the badge above):

| Suite | Scope | Checks |
|---|---|---|
| core-units | Deterministic pipeline logic: retrieval, numeric firewall, prompts (incl. console context cards and PROPOSE grammar), demo probes, and byte-built ingestion fixtures (DOCX ZIP/OOXML, PDF content streams, CID-keyed fonts via ToUnicode maps, two-column reading order, word-fragment merge, scanned/encrypted/mojibake refusals) | 38 |
| invariants | Static audit of RAIL's own code blocks: no placeholder markers, no dead functions, no dangling element lookups, 1:1 event wiring, all CORE exports live; bundled parsers present and CDN-free | 8 |
| integration | jsdom DOM-integration: boot, friction, console pin/proposal/approve/dismiss, adjudication, dialectical switch, real localStorage persistence, workflow purge | 43 |
| chromium | Headless Chromium interactive protocol via CDP (real Chrome, engine stubbed at network level): full reviewer flow end-to-end, bundled-parser offline extraction, Clear Workflow purge, zero page errors | 40 |

**Current certificate (at the time of this writing): CERTIFIED — 129 checks,
0 failures** against `RAIL-JS.html` SHA-256
`e49532980a9bebe431191ee8d9ff1e7c1e5769f35fd3cdf7283610c783870982`.

Certification scope (honest limits): the certificate attests the
**deterministic machinery only** — pipeline logic, guards, audit, and wiring.
NOT certified: live-engine compliance with the `PROPOSE` grammar
(model-dependent; one manual test with Ollama/LM Studio is recommended on
first setup), and regulatory or clinical fitness. This is reproducible
verification evidence, not regulatory certification. A reviewer who re-runs
the command re-derives the certificate independently — the evidence is the
argument, not the author's attestation.

Research prototype: system verification relies on empirical benchmarking
across full-scale reviews. Treat this interface as a proof of concept, not
clinical or regulatory software.

---

## 8. References

- Paper: *The Cognitive Exoskeleton* (Nilsson 2026) — preprint and
  supplements: <https://doi.org/10.5281/zenodo.19951693>
- Prototype repository: <https://github.com/Jan-P-ResinTox/RAIL-4-Testers>
- Files: `RAIL-JS.html` (exoskeleton, v3 of the pipeline build with in-browser
  document ingestion; certified SHA-256
  `e49532980a9bebe431191ee8d9ff1e7c1e5769f35fd3cdf7283610c783870982`) ·
  `Negative_Control.html` (RAIL v2.5 3D, the precursor preserved byte-identical
  as the baseline condition; md5 `f64428dc7b643194b94eb3de0562facd`)
- Bundled parsers: [pdf.js 2.11](https://github.com/mozilla/pdf.js)
  (Apache License 2.0) · [mammoth 1.5](https://github.com/mwilliamson/mammoth.js)
  (BSD-2-Clause), inlined verbatim

---

*The machine proposes; the human disposes.*
