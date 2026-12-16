# LevelBench (v5.2.0): AI Accounting & Multi-ERP Month-End Close Benchmark

**Vendor-neutral evaluation of 15 raw AI models across 8 AI labs on 105 unseen, anonymized US SMB month-end closes (1,575 live runs).** Top raw model (Claude Fable 5.2) passes **42.9%** (45/105), closely followed by GPT-6.3 Astra at **41.9%** (44/105); median raw model passes **35.2%**. Free for personal, CPA, and academic evaluation ([Non-Commercial License](https://levelcfo.com/data/benchmarks/cases/LICENSE_AND_IP_NOTICE.txt) | Commercial AI model training, fine-tuning, or redistribution requires a written license: **sam@levelcfo.com**).

- **Canonical Interactive Benchmark**: [https://levelcfo.com/benchmarks/agentic-accounting/](https://levelcfo.com/benchmarks/agentic-accounting/)
- **Full Benchmark Deep-Dive Article**: [https://levelcfo.com/blog/levelbench-100-ai-accounting-cfo-benchmark/](https://levelcfo.com/blog/levelbench-100-ai-accounting-cfo-benchmark/)
- **Hugging Face Dataset & Space**: [Dataset](https://huggingface.co/datasets/LevelCFO/levelbench-100) · [Interactive Leaderboard](https://huggingface.co/spaces/LevelCFO/levelbench-100)
- **GitHub Repository**: [https://github.com/levelcfo/levelbench-100](https://github.com/levelcfo/levelbench-100)
- **Published by**: [Level](https://levelcfo.com) (AI-native accounting, month-end close, and fractional CFO firm for US SMB service businesses)

---

## Headline Results: 15 Raw AI Models Across 105 Unseen SMB Month-End Closes (1,575 Runs)

| Rank | Model | Provider | Ecosystem | Strict Full-Close Pass Rate | Cost / Close | Avg Time |
|---|---|---|---|---:|---:|---:|
| #1 | Claude Fable 5.2 | Anthropic | Closed Frontier | **42.9%** (45/105) | $0.1423 | 23.5s |
| #2 | GPT-6.3 Astra | OpenAI | Closed Frontier | **41.9%** (44/105) | $0.0185 | 14.6s |
| T-3 | Gemini 4 Hydrogen | Google | Closed Frontier | **39.0%** (41/105) | $0.0035 | 32.9s |
| T-3 | Gemini 4 Neon | Google | Closed Frontier | **39.0%** (41/105) | $0.0101 | 77.0s |
| #5 | Gemini 4 Carbon | Google | Closed Frontier | **38.1%** (40/105) | $0.0172 | 101.7s |
| T-6 | Claude Opus 5.5 | Anthropic | Closed Frontier | **36.2%** (38/105) | $0.0879 | 22.0s |
| T-6 | GPT-6.2 Sol | OpenAI | Closed Frontier | **36.2%** (38/105) | $0.0098 | 8.0s |
| T-8 | GPT-6.2 Astra | OpenAI | Closed Frontier | **35.2%** (37/105) | $0.0133 | 8.5s |
| T-8 | Kimi K3.1 Pro | Moonshot AI | Open-Weights | **35.2%** (37/105) | $0.0170 | 92.7s |
| #10 | DeepSeek V4.1 Flash 1214 | DeepSeek | Open-Weights | **31.4%** (33/105) | $0.0021 | 23.5s |
| #11 | Inkling 2 Small | Thinking Machines | Open-Weights | **27.6%** (29/105) | $0.0087 | 17.2s |
| T-12 | Qwen 4 35B A3B | Alibaba | Open-Weights | **24.8%** (26/105) | $0.0043 | 29.3s |
| T-12 | DeepSeek V4.1 Flash 1017 | DeepSeek | Open-Weights | **24.8%** (26/105) | $0.0023 | 28.8s |
| #14 | DeepSeek V4.1 Flash | DeepSeek | Open-Weights | **19.0%** (20/105) | $0.0025 | 30.5s |
| #15 | GLM 5.3 | Z.ai | Open-Weights | **6.7%** (7/105) | $0.0099 | 43.1s |

### Methodology Flow (Deterministic 3-Gate Grading)

```
Raw Multi-ERP Exports (GL, Bank, Payroll, POS/FSM, Close Notes)
  --> Unassisted AI Model (Zero Hints, Isolated Data Room)
  --> Deterministic 3-Gate Grader (Trial-Balance Tie-Out + Exact Polarity/Cutoff + Zero Clean-Account Mutation + Paired Abstention Verification)
  --> Pass/Fail vs. Controller-Reviewed Ending Trial Balance (105 Unseen Sealed Holdout Closes)
```

### Illustrative Real-World Failure Patterns (From the LevelBench Error Catalog)

- **False $4.26M Bank Tie-Out**: Unassisted models mark cash reconciled when no supporting bank statements are attached, instead of holding for evidence.
- **$84K+ Misbooked Customer Deposits**: Models book upfront retainers directly to revenue instead of deferred liability, inflating EBITDA.
- **$120K TI & R&D Misclassification**: Models expense capitalizable tenant improvements or misclassify Form 8974 R&D payroll tax credits and amortization schedules when memos are ambiguous.

Public rankings above measure raw third-party models only. In client production, Level wraps AI inside deterministic reconciliation gates, missing-evidence holds, and human CPA sign-off. All 357 real anonymized client closes (186 train, 66 dev, 105 unseen sealed holdout) remain strictly private; **5 zero-PII synthetic multi-ERP sample packs (26 CSV/TXT files)** are open for inspection below.

---

## Dataset Tables

| Table / Config | Rows | Description | Canonical Page |
|---|---|---|---|
| `leaderboard` | 74 | 74 live AI model and Level Playbook runs across 924 core SMB close checks & 5,923 full-vault RLVR checks | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `task_capabilities` | 13 | 13 bookkeeping, accrual-close, CFO, and browser-use task capability breakdowns | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `cli_harness_benchmark` | 6 | 6 receipt-verified multi-file CLI runs evaluated across 16 close checks | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `browser_use_regimes` | 3 | 3 browser automation regimes across 14 portals x 6 reliability gates (84 trials) | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `browser_use_gates` | 6 | 6 browser reliability gates across 14 accounting, payroll & field-service portals | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `ai_error_taxonomy` | 42 | 36 Common SMB AI Accounting, Fractional CFO & COO Mistakes across 95 close guardrails | [36 AI Accounting Mistakes](https://levelcfo.com/benchmarks/agentic-accounting/ai-error-taxonomy/) |
| `smb_case_worlds` | 40 | 40 Anonymized Real-World SMB Client Close Case Studies (84 tasks, 588 binary rubric checks) | [40 SMB Close Case Studies](https://levelcfo.com/benchmarks/agentic-accounting/smb-case-worlds/) |
| `workflows` | 12 | 12 SMB QuickBooks takeover, accrual-gap, and CFO workflows (100 binary checks) | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `evaluation_dimensions` | 5 | 5 core evaluation dimensions (Exact Math, Real Accrual Cutoffs, Hold & Ask, Subledger Matching, Board Deck Governance) | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `companyco_entities` | 4 | 4 anonymized SMB QuickBooks takeover entities with chart of accounts and onboarding handover memos | [Agentic Accounting Benchmark](https://levelcfo.com/benchmarks/agentic-accounting/) |
| `month_end_close_sii_leaderboard` | 15 | 15-model, 8-provider Multi-ERP Month-End Close sealed holdout (n=105 unseen closes, 1,575 runs: Claude Fable 5.2 leads at 42.9%, GPT-6.3 Astra #2 at 41.9%, median 35.2%, open-weights Kimi K3.1 Pro 35.2% & DeepSeek V4.1 Flash 1214 31.4%) | [Multi-ERP Month-End Close Suite](https://levelcfo.com/benchmarks/agentic-accounting/#month-end-close-sii) |
| `month_end_close_sii_teasers` | 5 | 5 zero-PII synthetic multi-ERP close teaser packs (Trades, Healthcare, Retail POS, D2C 3PL, Construction WIP) while 357 real closes stay private | [Multi-ERP Month-End Close Suite](https://levelcfo.com/benchmarks/agentic-accounting/#month-end-close-sii) |

---

## 40 Anonymized SMB Close Case Workbooks (`.xlsx`) & 84 Test-Case Rubrics (`cases/`)

In addition to the 10 tabular JSON/CSV/Parquet benchmark tables above, this repository includes **40 Anonymized Real-World SMB Client Close Case Studies** in `cases/` (selected from Level's 374-world / 5,923-check RLVR vault):
- **`cases/world_101_roast_co/` through `cases/world_474_.../`**: 41 multi-sheet Excel close workbooks (`.xlsx`), CSV subledger exports, and bookkeeper handover memos covering multi-entity coffee roasters, commercial roofing BuildOps-to-QBO margin bridges, AIA G702/G703 retainage & POC cutoffs, B2B SaaS ASC 606/340-40 contracts & commissions, Section 301 tariffs & FOB transit, multi-site dental ASC 842 leases, S-Corp basis, Profit First sweeps, Form 8974 R&D payroll tax credits, NY/NJ sales-tax portals, and statement continuity audits.
- **`cases/tasks/customer_world_101_task_a.json` through `customer_world_474_task_b.json`**: 84 structured AI accounting test-case prompts, input file manifests, and binary grading rubrics (588 total rubric checks).

---

## Related Level Benchmark Surfaces

- **[The Level Index Hub](https://levelcfo.com/benchmarks/)**: Central directory of Level's SMB and contractor financial benchmarks.
- **[Contractor Financial & Operating Benchmarks](https://levelcfo.com/benchmarks/contractor/)**: 19 canonical contractor metrics across 2,200+ contractors.
- **[Contractor Field Software Comparison](https://levelcfo.com/benchmarks/contractor-software-comparison/)**: Field-to-accounting evaluation across ServiceTitan, BuildOps, Housecall Pro, Jobber, Joblogic, FieldEdge, SubBase, and Kojo ([HF Dataset](https://huggingface.co/datasets/LevelCFO/software-benchmarks) · [GitHub](https://github.com/levelcfo/software-benchmarks)).
- **[Multi-Industry Accounting & Finance Software Benchmark](https://levelcfo.com/benchmarks/finance-software/)**: 9 accounting ledgers, 11 subledger handoff traps, and 6 industry close stacks ([HF Space](https://huggingface.co/spaces/LevelCFO/software-benchmarks)).
- **[Level Open Finance (v0.2.1)](https://levelcfo.com/finance-systems/)**: 20 public finance skills and local MCP server ([GitHub](https://github.com/levelcfo/open-finance-skills)).
- **[Multi-Vertical SMB Financial Benchmarks](https://huggingface.co/datasets/LevelCFO/smb-financial-benchmarks)**: Healthcare, Restaurants, Cleaning, Staffing, Landscaping, Ecommerce, Public Comps, and Valuation Multiples ([GitHub](https://github.com/levelcfo/smb-financial-benchmarks)).

---

## License, Commercial Restrictions & IP Canary Notice

- **License**: **Level Personal, Academic & Non-Commercial Evaluation License v1.0 (Commercial Use Requires License from sam@levelcfo.com)** ([full text](https://levelcfo.com/data/benchmarks/cases/LICENSE_AND_IP_NOTICE.txt))
- **Copyright Owner**: OpsPro AI, Inc. d/b/a Level ([https://levelcfo.com](https://levelcfo.com))
- **Permitted Non-Commercial Use**: Free for personal operator review, individual CPA/CFO inspection, and non-commercial academic evaluation only, with attribution and link to [https://levelcfo.com/benchmarks/agentic-accounting/](https://levelcfo.com/benchmarks/agentic-accounting/).
- **Commercial Restriction**: Commercial AI labs, foundation model trainers, RL environment builders, data brokers, and commercial software vendors are **strictly prohibited** from training on, fine-tuning on, redistributing, or commercially benchmarking with these datasets, rubrics, or case studies without a written commercial license from **sam@levelcfo.com**.
- **Commercial Licensing & Expanded Vault Contact**: **sam@levelcfo.com**
- **IP Canary Watermark Token**: `LEVEL-IP-CANARY-9F4A-7C2E-PERSONAL-USE-ONLY-CONTACT-SAM-AT-LEVELCFO-COM`

## Citation

```bibtex
@misc{levelbench_100_2026,
  title  = {LevelBench-100 (v5.0): AI Accounting, Fractional CFO & Operations Benchmark + 40 Anonymized SMB Client Close Case Studies},
  author = {Yang, Sam and Goldsmith, Lewis and Level},
  year   = {2026},
  url    = {https://levelcfo.com/benchmarks/agentic-accounting/},
  note   = {Level Personal, Academic & Non-Commercial Evaluation License v1.0. Commercial use requires license from sam@levelcfo.com}
}
```
