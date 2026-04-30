# GIDEON

**AI case analysis for criminal defense attorneys.**

> A former public defender built this so defense attorneys walk into every case with the same kind of structured analysis prosecutors get from their investigators — element by element, evidence checked against each one, before they open the file.

---

## What it does

You drop a discovery file in. GIDEON reads it, identifies the charges, decomposes each charge into the atomic legal elements the prosecution must prove, scores every piece of evidence against every element, and surfaces the gaps where the prosecution's case is weakest.

The defense attorney opens the case file already knowing where to push.

---

## Status

- **Live working product.** ~15,900 lines of code. 218 tests passing.
- **Three provisional patents filed** (PPA-3 and adjacent).
- **Atom dictionary:** 241 California felonies, decomposed by hand into 126 universal atomic legal elements against statutory text and CALCRIM.
- **Privacy architecture:** Encryption-at-rest (Fernet + macOS Keychain). Cloud-egress chokepoint that allows only typed atoms and placeholders to leave the device — never narrative content.
- **Submitted to The Legal Tech Fund** (April 2026). Decision pending.

---

## What's novel — Atom-Structured Retrieval (ASR)

ASR is a methodology proving that codified professional domains (criminal law, medical diagnosis, regulatory compliance) decompose into Boolean formulas over universal atomic dictionaries.

Empirical validation on 241 California felonies:
- **100% formula uniqueness** (every charge has a distinct atomic signature)
- **7.91-bit entropy** at theoretical maximum

Each charge becomes a Boolean formula over atoms. Each piece of evidence maps to the atoms it tends to satisfy, with strength ratings. Gap analysis runs mechanically.

ASR also dictates the privacy model: case work is expressed in atoms and typed placeholder codes, not narrative. Cross-case analytics never touch privileged content.

📄 **[ASR Paper v1.5 (PDF)](docs/ASR-Paper-v1.5.pdf)** — working paper, arXiv-bound

---

### ASR Paper — Abstract

> **Atom-Structured Retrieval: Decomposing Codified Professional Domains Into Boolean Formulas Over Universal Dictionaries of Atomic Elements**
> *Joshua Field — ForresterField, Santa Cruz, CA*
> *Working Draft v1 — Provisional Patent Filed 2026-04-03 (PPA-3)*
>
> Codified professional domains — criminal law, medical diagnosis, regulatory compliance — express decisions as evaluations of requirements against evidence, yet lack machine-readable representations of the requirements themselves. We introduce **Atom-Structured Retrieval (ASR)**: a five-layer methodology for decomposing any codified domain into Boolean formulas over finite dictionaries of irreducible atomic elements, providing a formal basis for structured evidence retrieval with completeness verification, mechanical gap analysis, and privacy-preserving analytics.
>
> In the criminal law embodiment, 80 atomic primitives organized into 9 semantic categories express 31 California felonies as unique Boolean formulas (v1), scaling to **126 atoms and 241 offenses** (v2) with all formulas remaining unique across **28,920 pairwise comparisons**. Formula uniqueness across all offenses yields **100% of theoretical maximum discriminative entropy** (4.95 bits at v1, **7.91 bits at v2**) — a 2.8–5.0× advantage over coarse categorical classification.
>
> We demonstrate that the atom dictionary functions as a retrieval specification for RAG systems — transforming retrieval evaluation from undirected semantic similarity into structured, atom-level completeness verification with hallucination detection. Anonymization using typed placeholders preserved 100% of analytical structure while removing all identifying information in a single-case proof of concept.
>
> The methodology is domain-general; cross-domain structural isomorphism is identified through literature review across criminal law, medical diagnosis (DSM-5), psychological assessment, and regulatory compliance, with experimental validation in the criminal law domain.
>
> **Keywords:** atom-structured retrieval, ASR, Boolean formula decomposition, legal AI, knowledge representation, RAG evaluation, structured retrieval, privacy-preserving analytics, criminal law, atomic elements

**Six experiments. Two scales. Census enumeration (no sampling).**

| # | Question | v1 (31 offenses) | v2 (241 offenses) |
|---|---|---|---|
| 1.1 | All formulas unique? | 31/31 (465 comparisons) | **241/241 (28,920 comparisons)** |
| 1.2 | Dictionary utilization | 82.5% of 80 atoms; Gini 0.599 | **95.2% of 126 atoms; Gini 0.640** |
| 1.3 | Discriminative entropy | 4.95 bits (100% of max) | **7.91 bits (100% of max)** |
| 1.4 | Minimal distinguishing set | 19 atoms | 69 atoms |
| 1.5 | Anonymization concordance | 8/8 atoms preserved | (v1 only) |
| 1.6 | Compound-term decompositions verified | 23/23 against statutory text | (v1 only) |

📄 **[Read the full paper (PDF)](docs/ASR-Paper-v1.pdf)** *(post pending — see below)*
🔒 **[Provisional Patent — PPA-3](https://patents.uspto.gov)** filed 2026-04-03; 24 claims protect the universal methodology and criminal-law embodiment.

---

## Privacy by construction

The threat model GIDEON addresses:

| Threat | Mitigation |
|---|---|
| Stolen device | Fernet encryption at rest; passphrase in OS keychain |
| Cloud-side privilege exposure | Single egress chokepoint; only `Proof` objects (atoms + placeholder codes) cross the boundary |
| Cross-case analytics leakage | Atom vocabulary is non-narrative by construction; per-firm scrypt-derived keys |
| Shared-DB de-anonymization | Per-firm key derivation; encrypted case IDs |

The privacy property is mechanical, not promised. The atom vocabulary is the privacy mechanism.

---

## Demo

📹 **[30-second walkthrough (Loom)](#)** *(link pending)*

A live discovery PDF → classification → element-by-element scoring → gap analysis → pre-flight summary, in under ninety seconds.

---

## Roadmap

**Now (Phase A):** California felonies live; encryption + cloud-egress chokepoint shipped.
**Next 90 days:** First public defender office pilot (~30 attorneys); external privacy audit.
**6 months:** Texas + New York atom dictionaries; case-management integrations (Clio, MyCase).
**12 months:** 10+ PD offices live; ASR paper peer-reviewed; aggregated-analytics architecture filed.

---

## Built by

**Joshua Field** — California Bar attorney (~1,200 cases as a public defender, 150 concurrent at peak), Obama Administration appointee (Peace Corps Press Director), MIT AI certificate. Self-taught builder; GIDEON is his third shipped system after UltrAI (multi-LLM orchestrator, patent-pending) and [HUB] (150K-line cognitive infrastructure).

I left criminal practice in 2013. I came back to the problem a decade later because no legal AI tool was solving it for the side of the courtroom whose job is the presumption of innocence.

- [LinkedIn](https://linkedin.com/in/joshuafield)
- [forresterfield.com](https://forresterfield.com)
- [GitHub](https://github.com/fieldjoshua) — [HUB] engine + UltrAI public

---

## Contact

For pilot inquiries, partnership, or research collaboration: **jfield@forresterfield.com**

The GIDEON code repository is private until the privacy architecture has been externally audited. Audit-ready demo available on request under NDA.

---

*Making the system fair.*
