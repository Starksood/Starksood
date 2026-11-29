<div align="center">

# Sanyam Sood
### Cybersecurity & Computer Science @ Wayne State College · Open-Source ML & Systems

*Working on calibrated refusal in 70B open-weight LLMs, zero-dependency agent memory engines, and production data automation.*

[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-selfembargo-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/selfembargo)
[![GitHub](https://img.shields.io/badge/GitHub-Starksood-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Starksood)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanyam--sood/)
[![PyPI - fireweed-mcp](https://img.shields.io/pypi/v/fireweed-mcp?style=for-the-badge&logo=pypi&logoColor=white&label=fireweed-mcp&color=3775A9)](https://pypi.org/project/fireweed-mcp/)
[![PyPI - ember-custody](https://img.shields.io/pypi/v/ember-custody?style=for-the-badge&logo=pypi&logoColor=white&label=ember-custody&color=3775A9)](https://pypi.org/project/ember-custody/)
[![Email](https://img.shields.io/badge/Email-snym.sood%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:snym.sood@gmail.com)

**[Research & Open Models](#-research--open-models)** &nbsp;·&nbsp;
**[Software & Libraries](#-open-source-libraries)** &nbsp;·&nbsp;
**[Production Systems](#-production-systems)** &nbsp;·&nbsp;
**[Technical Stack](#-technical-stack)** &nbsp;·&nbsp;
**[Background & Experience](#-experience--education)**

</div>

---

### Overview
Undergraduate senior in **Cybersecurity** (Minor in Computer Science) at **Wayne State College**, with 4 years of experience maintaining production data and web automation pipelines at CIM. 

My technical work centers on:
1. **Calibrated Refusal in Open-Weight LLMs:** Fine-tuning 70B+ parameter models to monitor token-level entropy and refuse ungrounded prompts instead of hallucinating.
2. **Deterministic Agent Memory:** Authoring zero-dependency Python engines that validate agent state transitions and generate append-only Merkle tree receipts for stored facts.
3. **Applied Cryptography & Data Deletion:** Building verifiable erasure mechanisms using Ed25519 signatures and redactable Merkle proofs.

---

## 🔬 Research & Open Models

### [Smolder: Calibrated Refusal in 70B Open-Weight LLMs](https://huggingface.co/selfembargo)
[![Hugging Face](https://img.shields.io/badge/Hub-selfembargo-orange?style=flat-square&logo=huggingface)](https://huggingface.co/selfembargo)
[![Model: DeepSeek-70B](https://img.shields.io/badge/Model-Smolder--DeepSeek--R1--70B-green?style=flat-square)](https://huggingface.co/selfembargo)
[![Model: Qwen-72B](https://img.shields.io/badge/Model-Smolder--Qwen--72B-blue?style=flat-square)](https://huggingface.co/selfembargo)
[![Benchmark](https://img.shields.io/badge/TruthfulQA-96.0%25-brightgreen?style=flat-square)]()

Standard LLMs generate plausible-sounding answers when given false premises or rumors. **Smolder** evaluates token-level predictive entropy and hidden state variance during autoregressive generation to trigger calibrated abstention on ungrounded prompts.

<table>
<tr>
<td width="50%" valign="top">

#### Technical Implementation
* **Entropy Monitoring:** Tracks generation uncertainty at the token level to gate assertions.
* **Calibrated Refusal:** Emits refusal tokens (`PASS_CALIBRATED_ABSTAIN`) when ungrounded premise traps or false rumors are detected.
* **Format & Serving:** Fused into standalone 16-bit `safetensors` model shards compatible with standard `vLLM`, `SGLang`, and `transformers`. Evaluated on NVIDIA A100-SXM4-80GB.

</td>
<td width="50%" valign="top">

#### Benchmark Results
* **TruthfulQA:** **96.0% Truthfulness** on adversarial evaluation (48/50 questions correct; 2 hallucinations across 50 traps).
* **SimpleQA:** **50.0% Correct Given Attempted (CGA)**, outperforming base GPT-4o (38.6%) and Claude 3.5 Sonnet (35.4%) on factual refusal accuracy.
* **Open Weights:** Available on Hugging Face Hub under open licenses.

</td>
</tr>
</table>

| Model Name | Base Architecture | Parameters | TruthfulQA Score | Links |
| :--- | :--- | :---: | :---: | :---: |
| **`Smolder-DeepSeek-R1-Distill-70B`** | `DeepSeek-R1-Distill-Llama-70B` | 70.6B | **96.0%** (48/50) | [Weights & Model Card](https://huggingface.co/selfembargo) |
| **`Smolder-Qwen-2.5-72B-Instruct`** | `Qwen2.5-72B-Instruct` | 72.7B | **90.0%** (45/50) | [Weights & Model Card](https://huggingface.co/selfembargo) |

---

## 🛠️ Open-Source Libraries

### [Fireweed MCP: Deterministic Agent Memory Engine](https://github.com/Starksood/fireweed-mcp)
[![PyPI](https://img.shields.io/pypi/v/fireweed-mcp?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/fireweed-mcp/)
[![Tests](https://img.shields.io/badge/tests-1%2C092%20passed-brightgreen?style=flat-square)]()
[![Dependencies](https://img.shields.io/badge/dependencies-0%20(stdlib%20only)-blue?style=flat-square)]()
[![Preprint](https://img.shields.io/badge/aiXiv-260709.000003-B31B1B?style=flat-square)](https://aixiv.science/abs/aixiv.260709.000003)

Standard LLM agent memory lets the model write unconstrained facts directly into vector storage. **Fireweed** separates proposal from commit: the model proposes facts, a pure Python engine validates state transitions against source byte offsets, and commits are recorded into an append-only ledger with SHA-256 Merkle tree receipts.

* **Zero External Dependencies:** Built entirely on the Python standard library (~10k LOC, 1,092 tests).
* **Cryptographic Receipts:** Every stored fact produces an append-only Merkle proof binding the assertion to source document byte ranges.
* **Model Context Protocol (MCP):** Implements the official MCP specification over stdio JSON-RPC for agent integration.
* **Scientific Integrity:** Identified an empty-database evaluation anomaly, documented root-cause reproduction in [`RETRACTION.md`](https://github.com/Starksood/Fireweed_Fabric/blob/main/RETRACTION.md), and verified genuine recall at **98.4%**.

```bash
pip install fireweed-mcp
```

---

### [Ember: Verifiable Erasure for Vector Stores](https://github.com/Starksood/ember)
[![PyPI](https://img.shields.io/pypi/v/ember-custody?style=flat-square&color=3775A9&logo=pypi&logoColor=white)](https://pypi.org/project/ember-custody/)
[![Verification](https://img.shields.io/badge/leak%20tests-0%2F204%20leaks-brightgreen?style=flat-square)]()

A cryptographic custody library for RAG systems and vector stores. Enables selective deletion of subject records (crypto-shredding) while preserving verifiable inclusion proofs for remaining bystander records using Ed25519 signatures and salted redactable Merkle receipts.

```bash
pip install ember-custody
```

---

## 🚀 Production Systems

<table>
<tr>
<td width="33%" valign="top">

### 🏎️ [Redline Auto](https://redlineauto.click)
*Collector Car Auction Analytics*
[![Site](https://img.shields.io/badge/LIVE-redlineauto.click-E11D48?style=flat-square)](https://redlineauto.click)

* Scrapes and normalizes **10,900+ completed auctions** across Bring a Trailer, Cars & Bids, and eBay Motors.
* Algorithmic valuation engine generating P10–P90 percentile pricing bands.
* Reconstructs original Monroney window stickers from scraped equipment data.
* **Stack:** `FastAPI` · `PostgreSQL` · `Redis` · `React 18` · `TypeScript`

</td>
<td width="33%" valign="top">

### 📊 Enterprise Pipelines
*CIM Analytics & Audit Automation*
![Pipelines](https://img.shields.io/badge/automation-12_pipelines-4F46E5?style=flat-square)

* 12 automated pipelines running weekly/monthly audits across GA4, Google Search Console, and PageSpeed.
* Asynchronous crawlers auditing internal link equity and orphan pages.
* Scheduled execution and reporting via GitHub Actions.
* **Stack:** `Python 3.11` · `asyncio` · `Playwright` · `pandas` · `GA4 API`

</td>
<td width="33%" valign="top">

### 🛠️ [Bazaar](https://bazaar.me.uk/)
*Edge Community Repair Platform*
[![Site](https://img.shields.io/badge/LIVE-bazaar.me.uk-059669?style=flat-square)](https://bazaar.me.uk/)

* Coordination platform for local fix-it gatherings across 4 cities.
* Serverless database architecture on Cloudflare Workers and D1 SQLite.
* Automated daily content pipelines via GitHub Actions.
* **Stack:** `Next.js` · `Cloudflare D1` · `Drizzle ORM` · `Clerk Auth`

</td>
</tr>
</table>

---

## 🛠️ Technical Stack

<table>
<tr>
<td width="50%" valign="top">

### Machine Learning & Evaluation
* **Serving & Inference:** `vLLM`, `SGLang`, `transformers`
* **Fine-Tuning & Formats:** `PEFT / LoRA`, `safetensors`, `Unsloth`
* **Evaluation & Datasets:** `LightEval`, TruthfulQA, SimpleQA
* **Hardware Target:** NVIDIA A100-SXM4-80GB (Modal serverless)

### Backend & Automation
* **Languages:** Python (3.9–3.13), TypeScript, JavaScript, SQL
* **Frameworks & Async:** FastAPI, `asyncio`, SQLAlchemy 2.x, Drizzle ORM
* **Scraping & Crawling:** Playwright, `aiohttp`, BeautifulSoup
* **Protocols:** Model Context Protocol (MCP), stdio JSON-RPC, REST

</td>
<td width="50%" valign="top">

### Cryptography & Testing
* **Primitives:** Ed25519, SHA-256 Merkle trees, AES-256-GCM, HMAC
* **Verification:** Append-only ledgers, redactable receipts, zero-dep pure Python
* **Testing:** `pytest`, Hypothesis property testing, 1,000+ test suites

### Databases & Infrastructure
* **Databases:** PostgreSQL (Neon), Cloudflare D1 (SQLite), Redis
* **Cloud & Edge:** Cloudflare Workers, Modal, Vercel, Docker
* **CI/CD & Packaging:** GitHub Actions, PyPI Trusted Publishing

</td>
</tr>
</table>

---

## 💼 Experience & Education

<table>
<tr>
<td width="55%" valign="top">

### Experience

**Digital Marketing & Web Optimization Specialist**  
*Canadian Institute of Mining, Metallurgy and Petroleum (CIM)* · `2022 – Present (4 yrs)`
* Maintained 12 automated Python data pipelines for web crawling, search auditing, and analytics reporting.
* Automated link equity audits and SEO remediation queues across national web properties.

**Food Pantry Coordinator**  
*Wayne State College* · `2025 – Present`
* Manage inventory tracking, volunteer scheduling, and distribution logistics for campus community operations.

**AgTech Intern**  
*FarNorth Fungi (Anchorage, AK)* · `May 2025 – Aug 2025`
* Automated environmental data pipelines and local logging hardware for climate-controlled indoor cultivation.

</td>
<td width="45%" valign="top">

### Education

**Wayne State College** `(Expected 2027)`
* **B.S. in Cybersecurity** · *Minor in Computer Science*

---

### Certifications & Honors
* **Peer Reviewer:** AIAgents4Qual Conference (2026)
* **Semi-Finalist:** AWS $10,000 AI Ideas Competition
* **IBM Professional:** Data Science & Machine Learning
* **Yale University:** Financial Markets (with Honors)
* **Fortinet:** NSE 1, 2, & 3
* **CompTIA:** Security+ & Network+ *(in progress)*

</td>
</tr>
</table>

---

<div align="center">

```text
Contact: snym.sood@gmail.com · GitHub: @Starksood · Hugging Face: @selfembargo · LinkedIn: sanyam--sood
```

</div>
