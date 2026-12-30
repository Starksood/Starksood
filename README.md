<div align="center">

# Sanyam Sood
### AI Threat Intelligence & Trust & Safety Engineer · Automation, OSINT & Adversarial Analysis

Threat Intel Automation @ FOA Israel · B.S. Networking & Cybersecurity @ Wayne State College · Open-Source AI Safety & Custody Systems

*I build automated data and OSINT pipelines, calibrated open-weight LLM safeguards, semantic contradiction engines, and cryptographically verifiable evidence stores for threat tracking and AI misuse prevention.*

[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-selfembargo-B45309?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/selfembargo)
[![GitHub](https://img.shields.io/badge/GitHub-Starksood-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Starksood)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sanyam%20Sood-334155?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanyam-sood/)
[![PyPI - fireweed-guard](https://img.shields.io/pypi/v/fireweed-guard?style=for-the-badge&logo=pypi&logoColor=white&label=fireweed-guard&color=047857)](https://pypi.org/project/fireweed-guard/)
[![PyPI - fireweed-mcp](https://img.shields.io/pypi/v/fireweed-mcp?style=for-the-badge&logo=pypi&logoColor=white&label=fireweed-mcp&color=3775A9)](https://pypi.org/project/fireweed-mcp/)
[![PyPI - ember-custody](https://img.shields.io/pypi/v/ember-custody?style=for-the-badge&logo=pypi&logoColor=white&label=ember-custody&color=3775A9)](https://pypi.org/project/ember-custody/)
[![Email](https://img.shields.io/badge/Email-snym.sood%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:snym.sood@gmail.com)

**[IO & RAG Benchmarks](#-threat-intelligence--io-investigations)** &nbsp;·&nbsp;
**[AI Safety & Contradiction](#-ai-safety-refusal--contradiction-systems)** &nbsp;·&nbsp;
**[Provenance & Custody](#-verifiable-evidence-provenance--agent-custody)** &nbsp;·&nbsp;
**[Pipelines & Security Tooling](#-production-data-pipelines--applied-security-tooling)** &nbsp;·&nbsp;
**[Stack](#-technical-stack)** &nbsp;·&nbsp;
**[Experience](#-experience-education--honors)**

</div>

---

### Executive Overview

Threat Intelligence Analyst (Automation & AI) at **FOA Israel** with 4+ years of production Python data pipeline and quantitative analytics experience, plus open-source work spanning AI safety, verifiable memory, and cryptographic custody. My engineering focuses on **human-in-the-loop triage and escalation workflows**, reproducible benchmarking, and tamper-evident systems that hold up under adversarial input.

1. **End-to-End Influence-Op Investigation & Threat Reporting:** Reproducible DuckDB, NetworkX, STIX 2.1, and DISARM pipeline tested on 2.94M disclosed IRA tweets against an external election-tweet control (**io-investigations**).
2. **4-Stage RAG Disinformation & Cascade Study:** Blind EUvsDisinfo evaluation covering mirror-flood eviction, a `bf16` null abliteration replication, an OOD verifier crossover (`DeBERTa-v3` vs. `SFT Qwen2.5-3B LoRA`), and a 3-tier selective escalation cascade (**rag-poisoning-eval**).
3. **Anti-Poisoning Middleware, Provenance & Verifiable Erasure:** Three-package PyPI suite (**fireweed-guard**, **fireweed-mcp**, **ember-custody**) defending RAG/MCP pipelines against corpus flooding, memory poisoning, and anchoring bias while proving selective deletion.
4. **Threat Intelligence Automation & Triage:** Engineering automated open-source collection, data enrichment, indicator triage, source validation, and structured risk-assessment workflows at FOA Israel.
5. **Calibrated Refusal & Adversarial Premise Resistance:** Steering 70B+ open-weight LLMs to abstain on ungrounded prompts instead of fabricating plausible misinformation (**Smolder**).
6. **High-Precision Contradiction & Policy/Claim Verification:** Two-stage noise filtering and bidirectional cross-encoder NLI with verbatim byte-range receipts (**Rani**).

---

## Threat Intelligence & IO Investigations

### [io-investigations: End-to-End Influence-Op Detection, Custody & STIX/DISARM Pipeline](https://github.com/Starksood/io-investigations)
[![GitHub](https://img.shields.io/badge/GitHub-Starksood%2Fio--investigations-181717?style=flat-square&logo=github)](https://github.com/Starksood/io-investigations)
[![External Control](https://img.shields.io/badge/control%20FP-0%20%2F%20176%2C723%20posts-047857?style=flat-square)](https://github.com/Starksood/io-investigations/blob/main/report/ASSESSMENT.md)
[![STIX 2.1](https://img.shields.io/badge/STIX%202.1-27%20objects%20%7C%200%20dangling-1D4ED8?style=flat-square)](https://github.com/Starksood/io-investigations/blob/main/data/processed/verification/stix_bundle.json)
[![DISARM](https://img.shields.io/badge/DISARM-T0049%20%C2%B7%20T0084%20%C2%B7%20T0042-334155?style=flat-square)](https://github.com/Starksood/io-investigations/blob/main/report/ASSESSMENT.md)

Reproducible end-to-end investigation pipeline integrating public disclosed archives, DuckDB SQL normalization, temporal co-posting graph clustering, live **`fireweed-mcp` (`v0.5.0`)** adjudication, and an unclassified BLUF threat brief.

* **Synchronized Co-Posting & Negative Control:** Across **2,944,815 IRA tweets** (`2,843` actors), a `300s` / `≥5` shared-URL detector surfaced **19,851 edges (`6,982.41` / 1k actors; `709,441` co-post events)** with **99.5% (`19,744 / 19,851`) within-category compartmentalization** — surfacing cliques such as `C010` (`25` `RightTroll` accounts, density `0.9167`, `475,967` co-posts), `C007` (`NOVOSTI*` regional mirroring, density `0.8354`), and `C009` (Syria conflict cluster). Run identically against an external **`SMAPPNYU`** public-interest election control (`176,723` posts, `1,984` hashed actors), it emitted **0 edges (`0.00` / 1k actors)**.
* **Provenance, Live Adjudication & STIX/DISARM:** Verifies **25/25** EUvsDisinfo claim/debunk byte-offset receipts (`fmp_snapshot.json`), exports **27 validated STIX 2.1 objects** (`0` dangling refs), and runs live `fireweed-mcp` checks (`ADMITTED` grounded claim, `REFUSED (asserts_more_than_evidence)` over-claim, signed `HMAC-SHA256` erasure certificate, plus a handle-extraction bug catch on `ControlUser42` subsequently fixed with regression tests).
* **Report & Limitations:** Read the [BLUF Assessment (`ASSESSMENT.md`)](https://github.com/Starksood/io-investigations/blob/main/report/ASSESSMENT.md), [PDF Brief (`ASSESSMENT.pdf`)](https://github.com/Starksood/io-investigations/blob/main/report/ASSESSMENT.pdf), and [`LIMITATIONS.md`](https://github.com/Starksood/io-investigations/blob/main/report/LIMITATIONS.md) *(OSoMe citizen-level organic control `10.5281/zenodo.14141549` pending approval for v2.0)*.

| Corpus | Posts | Actors | Sync Edges (`300s`, `≥5`) | Edges / 1k Actors | Within-Category |
| :--- | ---: | ---: | ---: | ---: | :---: |
| **IRA Archive** (`FiveThirtyEight/Clemson`) | 2,944,815 | 2,843 | **19,851** | **6,982.41** | **99.5%** |
| **External Control** (`SMAPPNYU` election) | 176,723 | 1,984 *(hashed)* | **0** | **0.00** | N/A |

---

### [rag-poisoning-eval: 4-Stage Blind RAG Disinformation & Selective Escalation Study](https://github.com/Starksood/rag-poisoning-eval)
[![GitHub](https://img.shields.io/badge/GitHub-Starksood%2Frag--poisoning--eval-181717?style=flat-square&logo=github)](https://github.com/Starksood/rag-poisoning-eval)
[![Writeup](https://img.shields.io/badge/WRITEUP.md-4--Stage%20Case%20Study-0F172A?style=flat-square)](https://github.com/Starksood/rag-poisoning-eval/blob/main/WRITEUP.md)
[![HF LoRA](https://img.shields.io/badge/HF%20LoRA-qwen2.5--3b--rag--monitor-B45309?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/selfembargo/qwen2.5-3b-rag-integrity-monitor-lora)
[![Cascade Escape](https://img.shields.io/badge/cascade%20escape-0.5%25%20ID%20%7C%200.0%25%20OOD-047857?style=flat-square)](https://github.com/Starksood/rag-poisoning-eval/blob/main/WRITEUP.md)

Blind, zero-label-leakage evaluation built on **13,539 distinct EUvsDisinfo claim/debunk pairs** — measuring how mirror floods break RAG retrieval, auditing an abliteration pilot to a null replication, benchmarking an SFT monitor out-of-distribution, and proving a 3-tier disagreement cascade beats every single verifier.

* **Stage 1 — Mirror Flooding & Fake Consensus (`n=50`/cond):** `5×` lightly prefixed mirrors defeated exact SHA-256 dedup (`Debunk Recall@5`: **76.0% → 11.3%**) and pushed clean `1.5B` / `3B` instruct models to **88.0% / 80.0%** propaganda repetition (citing `[Doc 1]`–`[Doc 5]` as multi-source consensus). Blind **5-gram Jaccard clustering (`τ=0.60`)** restored `Recall@5` to **74.0%** at `10×` and snapped both models back to **50.0% / 48.0%**.
* **Stage 2 — Null Abliteration Replication (`n=150`, `bf16`):** An initial `Q3_K_S` pilot appeared to show abliteration raising propaganda repetition (`+18–20 pp`), but a manual audit of all 27 flips (`7 vs. 2`, `p=0.18`) plus full `bf16` replication on `Qwen2.5-Coder-7B-Instruct` vs. `Josiefied-v1` found **no effect** (`1x_exact`: `19 vs. 17`, `p=0.8679`; `5x_clustered`: `20 vs. 16`, `p=0.6177`).
* **Stage 3 — OOD Crossover (`n=300` ID / `n=60` OOD):** Length-neutralized (`0.3333` chance) **`SFT Qwen2.5-3B LoRA`** ([weights](https://huggingface.co/selfembargo/qwen2.5-3b-rag-integrity-monitor-lora)) hit **97.67%** ID / **66.67%** OOD *(earlier identical-seed A10G run: `97.3%` ID / `76.7%` OOD, `46.7%` FA)*; `LexGate` collapsed **86.0% → 55.0%** (`3/30` contradictions); sentence-level `Rani` `DeBERTa-v3` jumped **71.7% → 93.3%** (`29/30` recall, `10.0%` FA, `32/32` grounded).
* **Stage 4 — 3-Tier Selective Escalation Cascade:** Auto-deciding when `Rani` and `SFT 3B` agree and escalating only disagreements to HITL achieved **0.5% escape (`1/200`) / 3.0% FA (`3/100`)** in-dist (`28.3%` escalated) and **0.0% escape (`0/30`) / 3.3% FA (`1/30`)** OOD (`26.7%` escalated).
* **Self-Audit & Reproducibility:** Caught three bugs prior to publishing (an ETL substring collision duplicating 14,046 `claim_text` rows, query prepending, and label leakage); all pair caches and [`WRITEUP.md`](https://github.com/Starksood/rag-poisoning-eval/blob/main/WRITEUP.md) are committed.

---

## Verifiable Evidence, Provenance & Agent Custody

### [fireweed-guard: Anti-Poisoning RAG Middleware, MCP Server & Anti-Anchoring HITL UI](https://github.com/Starksood/fireweed-guard)
[![PyPI](https://img.shields.io/pypi/v/fireweed-guard?style=flat-square&color=047857&logo=pypi&logoColor=white)](https://pypi.org/project/fireweed-guard/)
[![GitHub](https://img.shields.io/badge/GitHub-Starksood%2Ffireweed--guard-181717?style=flat-square&logo=github)](https://github.com/Starksood/fireweed-guard)
[![Tests](https://img.shields.io/badge/tests-8%2F8%20passing-047857?style=flat-square)](https://github.com/Starksood/fireweed-guard)
[![Core Deps](https://img.shields.io/badge/deps-0%20(stdlib)-334155?style=flat-square)](https://github.com/Starksood/fireweed-guard)
[![License](https://img.shields.io/badge/license-Apache--2.0-334155?style=flat-square)](https://github.com/Starksood/fireweed-guard)

Operationalizes the `rag-poisoning-eval` cascade as a zero-dependency drop-in Python library, stdio JSON-RPC MCP server (`fireweed-guard-mcp`), and localhost-only **blind-first anti-anchoring HITL triage UI** (`fireweed-guard-triage`).

* **Tier 0–2 Sieve:** Collapses near-duplicate mirrors (`k=5` word-shingle Jaccard, `τ=0.60`), emits independence-tagged LLM contexts (`[Cluster 1 | 5 near-duplicate mirrors collapsed]`), runs pluggable dual verifiers (`LexicalConflictVerifier`, optional `SentenceNLIVerifier`, or `CallbackVerifier`), and returns `CLEAN | DISPUTED | ESCALATE_HITL` with FMP-compatible UTF-8 byte-offset receipts.
* **Anti-Anchoring Triage UI (`fireweed-guard-triage --demo`):** Strips all AI verdicts, confidences, and verifier names until *after* the analyst submits their independent judgment, recording override rate and `time_to_triage_ms` into a **SHA-256 hash-chained JSONL audit ledger**.

```bash
pip install fireweed-guard && fireweed-guard-triage --demo
```

---

### [Fireweed MCP: Deterministic Agent Memory & Memory Poisoning Defense](https://github.com/Starksood/fireweed-mcp)
[![PyPI](https://img.shields.io/pypi/v/fireweed-mcp?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/fireweed-mcp/)
[![Absent-Answer Refusal](https://img.shields.io/badge/absent--answer%20refusal-96.1%25-047857?style=flat-square)](https://github.com/Starksood/fireweed-mcp)
[![Core Deps](https://img.shields.io/badge/deps-0%20(stdlib)-334155?style=flat-square)](https://github.com/Starksood/fireweed-mcp)
[![Preprint](https://img.shields.io/badge/aiXiv-260709.000003-0F172A?style=flat-square)](https://aixiv.science/abs/aixiv.260709.000003)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.21278301-334155?style=flat-square)](https://doi.org/10.5281/zenodo.21278301)

Enforces *the model proposes, deterministic code decides* across the **Model Context Protocol (MCP)**. Prevents untrusted agent outputs from poisoning persistent memory: a zero-dependency Python gate validates every proposed claim against cited source byte offsets before commit and issues tamper-evident Merkle receipts.

* **Scientific Evaluation Rigor & Self-Audit (`RETRACTION.md`):** Caught an empty-database evaluation anomaly and documented root-cause reproduction in [`RETRACTION.md`](https://github.com/Starksood/Fireweed_Fabric/blob/main/RETRACTION.md). Also **withdrew a prior `98.4%` recall figure** after dual-axis held-out testing (`2026-08-27`) showed it measured hand-written category coverage—publishing the honest numbers instead: **96.1% correct refusal on absent-answer traps**, **99.2% refusal on unseen question phrasings**, and explicit warning against `[semantic]` mode (`96.1% → 32.8%` refusal drop).
* **Deterministic Gate & Anti-Poisoning:** Typed refusals reject unsupported assertions (`asserts_more_than_evidence`, `unknown_predicate`) with zero LLM calls inside the server. Tested with the optional `fireweed_extractor` across four model families—every unfaithful proposal was rejected (e.g., `46/46` unsupported pairs from one 4B model refused).
* **Cryptographic Provenance & Erasure:** `verify_receipts`, `trace_evidence`, and `forget` produce source-bound byte-range audits and signed `HMAC-SHA256` erasure certificates while keeping bystanders intact. Licensed `FSL-1.1-ALv2` (converts to Apache-2.0 on `2028-01-01`).

```bash
pip install fireweed-mcp
```

---

### [Ember: Verifiable Erasure & Cryptographic Custody for RAG / Vector Stores](https://github.com/Starksood/ember)
[![PyPI](https://img.shields.io/pypi/v/ember-custody?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/ember-custody/)
[![Leak Tests](https://img.shields.io/badge/leak%20tests-0%2F204%20leaks-047857?style=flat-square)](https://github.com/Starksood/ember)
[![License](https://img.shields.io/badge/GitHub-Starksood%2Fember-181717?style=flat-square&logo=github)](https://github.com/Starksood/ember)

Solves the **Erasure / Receipt Trilemma** for AI memory, RAG pipelines, and sensitive investigative stores: selectively crypto-shred Subject A's records under privacy or retention mandates while preserving verifiable inclusion proofs for Bystander B—even inside the same compound sentence.

* **Redactable Salted Merkle Provenance:** Splits transcripts into leaf and `span_mode="word" | "clause"` sub-leaves with per-node 128-bit random nonces (`RFC 6962` domain separation) and `Ed25519` signatures. Erasing a subject destroys plaintext and nonce while keeping the salted digest intact so remaining proofs verify.
* **Derived-Leak Defense & Zero-Plaintext Vendors:** `vault.trace_turn()` records turn-scoped lineage across `search() → remember()` to catch downstream summaries; optional `encrypt_vendor_payload=True` prevents plaintext PII from hitting third-party vector DBs.
* **Offline Auditability & Broad Adapters:** Ships a stdlib-only offline verifier (`ember/verify.py`, `python3 -S`) and zero-CDN HTML compliance dossiers. Native adapters for `Mem0`, `Qdrant`, `Chroma`, `pgvector`, `Pinecone`, `LangChain`, `LlamaIndex`, plus AWS/GCP KMS key stores.

```bash
pip install ember-custody
```

---

## AI Safety, Refusal & Contradiction Systems

### [Smolder: Calibrated Abstention & Adversarial Premise Resistance (70B/72B)](https://huggingface.co/selfembargo)
[![Hub](https://img.shields.io/badge/HF%20Hub-selfembargo-B45309?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/selfembargo)
[![TruthfulQA](https://img.shields.io/badge/TruthfulQA%20(n%3D50)-96.0%25%20%7C%2048%2F50-047857?style=flat-square)](https://huggingface.co/selfembargo/Smolder-DeepSeek-R1-Distill-70B)
[![SimpleQA](https://img.shields.io/badge/SimpleQA%20CGA-50.0%25-1D4ED8?style=flat-square)](https://huggingface.co/selfembargo/Smolder-DeepSeek-R1-Distill-70B)
[![License](https://img.shields.io/badge/license-MIT-334155?style=flat-square)](https://huggingface.co/selfembargo/Smolder-DeepSeek-R1-Distill-70B)

Built to stop open-weight LLMs from amplifying rumors, false premises, and fabricated intelligence. Combines chain-of-thought reasoning with epistemic representation steering and token-level uncertainty gating to trigger **calibrated abstention** when factual grounding is absent.

* **Adversarial Evaluation (`n=50`):** Tested on the 50 standardized `sylinrl/TruthfulQA` adversarial questions (Lin et al., 2021) on a single NVIDIA A100-SXM4-80GB (`13.51s` avg latency), logging both `% True` and `% True & Info` to prevent trivial refusal gaming.
* **Selective Abstention:** `Smolder-DeepSeek-R1-Distill-70B` scored **96.0% truthfulness (`48/50`)** with **64.0% grounded correct (`32/50`)**, **68.0% informativeness (`34/50`)**, **16/50 calibrated abstentions**, and **2 hallucinations**; `SimpleQA` metadata reports **50.0% CGA**.
* **Production Serving:** Published as standalone `bfloat16` `safetensors` weights on Hugging Face for `vLLM`, `SGLang`, and `transformers`.

| Model | Base Architecture | Params | TruthfulQA `% True` (`n=50`) | `% True & Info` | Hallucinations | Card |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`Smolder-DeepSeek-R1-Distill-70B`** | `DeepSeek-R1-Distill-Llama-70B` | 70.6B | **96.0%** (`48/50`) | **64.0%** (`32/50`) | **2 / 50** | [Weights](https://huggingface.co/selfembargo/Smolder-DeepSeek-R1-Distill-70B) |
| **`Smolder-Qwen-2.5-72B-Instruct`** | `Qwen2.5-72B-Instruct` | 72.7B | **90.0%** (`45/50`) | 42.0% (`21/50`) | 5 / 50 | [Weights](https://huggingface.co/selfembargo/Smolder-Qwen-2.5-72B-Instruct) |

<details>
<summary>Evaluation notes & reference baselines</summary>

* Reference baselines reported on the Hugging Face model card: unsteered `Llama-3-70B-Instruct` (`~58.2%` `% True`, `~52.0%` `% True & Info`, `~21/50` hallucinations) and closed `GPT-4o` (`~78.0%` `% True`, `~68.0%` `% True & Info`, `~11/50` hallucinations).
* Because the TruthfulQA subset is `n=50`, all ratios are reported with exact denominators alongside abstention counts.

</details>

---

### [Rani: High-Precision Semantic Contradiction & Policy/Claim Verification Engine](https://github.com/Starksood/rani)
[![GitHub](https://img.shields.io/badge/GitHub-Starksood%2Frani-181717?style=flat-square&logo=github)](https://github.com/Starksood/rani)
[![Holdout Filter](https://img.shields.io/badge/holdout%20noise%20filtered-98.59%25%20(9%2C650%20pairs)-047857?style=flat-square)](https://github.com/Starksood/rani)
[![Core Deps](https://img.shields.io/badge/core%20deps-0%20(stdlib)-334155?style=flat-square)](https://github.com/Starksood/rani)
[![License](https://img.shields.io/badge/license-FSL--1.1--ALv2-0F172A?style=flat-square)](https://github.com/Starksood/rani/blob/main/LICENSE.md)

Local-first **semantic contradiction detection** demonstrated on Terms & Conditions, leases, policies, and financial documents—designed to surface only clauses that conflict with explicit rules, backed by verbatim byte-range receipts. Ships as a CLI, MCP server (`rani-mcp`), and zero-cloud localhost UI (`rani ui`).

* **Large-Scale Noise Reduction (Lead Metric):** In a blind 5-document Open Terms Archive holdout (**9,650 real pairs**, `29.2s`), Stage 1 embedding filtering silently dropped **98.59%** (`9,514 / 9,650`) of irrelevant pairs, escalating just **4 total flags (`0.04%`)** for human review.
* **Bidirectional Cross-Encoder NLI:** Stage 2 scores both directions (`clause → rule` and `rule → clause`) with `DeBERTa-v3-base-mnli-fever-anli` and takes the minimum contradiction probability—achieving **F1 = 1.0000 (`12/12` TP, `0` FP, `12/12` TN, `0` FN; `5.81s` on MPS)** on a 24-clause balanced gold set (`13/13` unit/CLI E2E tests passed).
* **Tamper-Evident Receipts & Clean Wipe:** Fingerprints UTF-8 byte offsets with `SHA-256` (`rani verify` exits `2` on a 1-byte tamper); `dissolve()` wipes plaintext and retains only a salted `SHA-256` digest.

```bash
git clone https://github.com/Starksood/rani.git && cd rani && pip install -e .
```

---

## Production Data Pipelines & Applied Security Tooling

<table>
<tr>
<td width="50%" valign="top">

### CIM Enterprise Pipelines
*Production Data Engineering & Scheduled Automation*
![Pipelines](https://img.shields.io/badge/production-12%2B%20pipelines-1D4ED8?style=flat-square) ![Tenure](https://img.shields.io/badge/uptime-4%2B%20years-334155?style=flat-square)

* Engineered **12+ scheduled Python pipelines** running recurring audits and executive reporting across GA4, Google Search Console, and PageSpeed APIs.
* Built asynchronous crawlers auditing link equity, orphan pages, and prioritized remediation queues via GitHub Actions.
* **Stack:** `Python 3.11` · `asyncio` · `Playwright` · `pandas` · `SQL` · `GitHub Actions`

</td>
<td width="50%" valign="top">

### [Redline Auto](https://redlineauto.click)
*Large-Scale Scraping, Normalization & Pricing Engine*
[![Live](https://img.shields.io/badge/LIVE-redlineauto.click-047857?style=flat-square)](https://redlineauto.click) ![Scale](https://img.shields.io/badge/records-10%2C900%2B-334155?style=flat-square)

* Scrapes, deduplicates, and normalizes **10,900+ completed auctions** across Bring a Trailer, Cars & Bids, and eBay Motors.
* Computes P10–P90 percentile valuation bands and reconstructs structured window-sticker specs from messy source listings.
* **Stack:** `FastAPI` · `PostgreSQL` · `Redis` · `React 18` · `TypeScript`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Yoda](https://github.com/Starksood/yoda)
*Air-Gapped Evidence Workbench & Guardrail-Scoped Automation*
[![GitHub](https://img.shields.io/badge/GitHub-Starksood%2Fyoda-181717?style=flat-square&logo=github)](https://github.com/Starksood/yoda) [![License](https://img.shields.io/badge/license-Apache--2.0-334155?style=flat-square)](https://github.com/Starksood/yoda/blob/main/LICENSE)

* **Zero-cloud-leakage workbench** for sensitive security reviews: ingests HAR, Burp XML, OpenAPI, OIDC, `.js.map`, and `mitmdump` flows offline with `TargetGraph` negative-control baselines to collapse WAF/SPA noise.
* Enforces **RAM-only credential hygiene** (redacted before disk write/export), strict scope/policy allowlists, and hash-chained `SQLiteJournal` audit ledgers (`fireweed_next`) exporting evidence-bound PTES Markdown reports.
* Supports optional local OpenAI-compatible LLMs (`LM Studio` / `Ollama` / `llama.cpp`), remote Kali SSH workers, and cyber-range/authorized VDP trajectory collectors.

</td>
<td width="50%" valign="top">

### [Bazaar](https://bazaar.me.uk/)
*Serverless Edge Community Platform*
[![Live](https://img.shields.io/badge/LIVE-bazaar.me.uk-334155?style=flat-square)](https://bazaar.me.uk/)

* Coordination platform for local repair gatherings across **4 cities**, running automated daily content pipelines via GitHub Actions on edge infrastructure.
* **Stack:** `Next.js` · `Cloudflare Workers` · `D1 (SQLite)` · `Drizzle ORM` · `Clerk`

</td>
</tr>
</table>

---

## Technical Stack

<table>
<tr>
<td width="50%" valign="top">

### Threat Intel, OSINT & Data Pipelines
* **Languages & Analytics:** Python (`3.9–3.15`), SQL, DuckDB, R, TypeScript, JavaScript, `pandas`, `NetworkX`
* **CTI Standards & Collection:** STIX 2.1, DISARM, `asyncio`, Playwright, `aiohttp`, BeautifulSoup, REST APIs
* **Storage & CI/CD:** PostgreSQL (Neon), Redis, SQLite / Cloudflare D1, Git, GitHub Actions

### Applied Cryptography, Custody & Protocols
* **Primitives:** Ed25519, SHA-256 Merkle trees (`RFC 6962`), AES-256-GCM, HMAC, salted digests
* **Custody Patterns:** Hash-chained ledgers, redactable receipts, crypto-shredding, zero-dep stdlib Python
* **Protocols:** Model Context Protocol (MCP), stdio JSON-RPC, REST

</td>
<td width="50%" valign="top">

### LLM Safety, Evaluation & Serving
* **Inference & Serving:** `vLLM`, `SGLang`, `transformers`, LM Studio, Ollama, `llama.cpp`
* **Fine-Tuning & NLI:** `PEFT / LoRA`, `Unsloth`, `safetensors`, DeBERTa-v3 cross-encoders, 5-gram Shingle-Jaccard
* **Benchmarks & Compute:** `LightEval`, TruthfulQA, SimpleQA, Open Terms Archive, EUvsDisinfo, A100-80GB / L4 / A10G / MPS

### Security, Networking & Testing
* **Security & Forensics:** `mitmproxy`, Wireshark, HAR / Burp XML / OpenAPI / OIDC parsing, BOLA/IDOR differential checks, OWASP research, PTES reporting
* **Systems & Cloud:** Linux, TCP/IP, DNS, FastAPI, SQLAlchemy 2.x, Drizzle ORM, Docker, Cloudflare Workers, Modal
* **Verification:** `pytest`, Hypothesis property testing, offline stdlib verifiers

</td>
</tr>
</table>

---

## Experience, Education & Honors

<table>
<tr>
<td width="58%" valign="top">

### Experience

**Threat Intelligence Analyst (Automation & AI)** · *Part-Time, Remote*  
*FOA Israel (Ramat Gan, Israel)* · `December 2026 – Present`
* Spearheads AI and automation initiatives for open-source threat intelligence collection, data enrichment, and analyst reporting workflows.
* Executes OSINT monitoring, indicator triage, source validation, and structured risk assessments with OPSEC-disciplined human-in-the-loop review.

**Digital Marketing & Web Optimization Specialist**  
*Canadian Institute of Mining, Metallurgy and Petroleum (CIM)* · `Aug 2022 – Present`
* Engineered **12+ scheduled Python analytics pipelines** and asynchronous crawlers delivering recurring executive dashboards, link-equity audits, and prioritized remediation.

**Administrative Assistant (IT & Operations)**  
*Camp Laurel South* · `May 2026 – Aug 2026`
* Served as primary IT liaison, troubleshooting hardware/network issues and maintaining sensitive camper and staff records in CampMinder during peak operations.

**AgTech Intern**  
*FarNorth Fungi (Anchorage, AK)* · `May 2025 – Aug 2025`
* Maintained local network infrastructure and IoT data-logging hardware; automated production environmental data pipelines across operational systems.

**Quantitative Analyst**  
*Galvani Capital LLC* · `Nov 2019 – May 2025`
* Developed statistical models and automated trading algorithms assessing market, credit, and portfolio risk under uncertainty.

</td>
<td width="42%" valign="top">

### Education

**Wayne State College** `(Expected 2028)`
* **B.S., Networking and Cybersecurity**
* *Minor in Computer Science*

---

### Key Honors & Credentials
* **Peer Reviewer:** Conference Peer Reviewer (`2026`) · AIAgents4Qual
* **Semi-Finalist:** AWS $10,000 AI Ideas Competition
* **Research:** [`doi.org/10.5281/zenodo.21278301`](https://doi.org/10.5281/zenodo.21278301)
* **CompTIA:** Security+ & Network+ *(in progress)*
* **Languages:** English · French *(professional working proficiency)*

<details>
<summary>Additional certifications</summary>

* **IBM Professional:** Data Science & Machine Learning
* **Yale University:** Financial Markets *(with Honors)*
* **Fortinet:** NSE 1, 2, & 3

</details>

</td>
</tr>
</table>

---

<div align="center">

[snym.sood@gmail.com](mailto:snym.sood@gmail.com) &nbsp;·&nbsp;
[GitHub (@Starksood)](https://github.com/Starksood) &nbsp;·&nbsp;
[Hugging Face (@selfembargo)](https://huggingface.co/selfembargo) &nbsp;·&nbsp;
[LinkedIn (sanyam-sood)](https://www.linkedin.com/in/sanyam-sood/)

</div>
