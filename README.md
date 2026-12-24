# `opscore-eval` — Open Enterprise AI Deployment Benchmark (Apache 2.0)

> **93% accuracy sounds great in a demo. In a real warehouse, it means 7 wrong shipments out of every 100 orders.**

`opscore-eval` is a zero-dependency, Apache 2.0 benchmark and deterministic policy-gate harness for testing whether an AI pipeline is actually safe to touch production ERPs, EHRs, claims systems, and legal CLMs.

## What It Tests
1. **20-PO Industrial Distribution Benchmark:** Messy customer POs with fuzzy SKU nicknames, pack-size traps (`EA` vs `PK10`), below-floor pricing, stockouts, and unmapped buyers.
2. **Deterministic Policy-Gate Routing:** Enforces **≥ 98.5% field accuracy** and **100.0% policy-gate hold accuracy** (zero silent pass-through of risky orders).
3. **Adversarial Prompt-Injection Firewall:** Red-teams untrusted external documents attempting instruction overrides, margin bypasses, or system-prompt exfiltration.
4. **Public Model Leaderboard (`leaderboard.json`):** Compares frontier models + deterministic gates vs. raw LLMs and legacy OCR/RPA on accuracy, latency, and cost per 1,000 POs.

## Quick Start (Zero Dependencies — Python 3.10+)
```bash
git clone https://github.com/mehtama1234/opscore-eval.git
cd opscore-eval
python benchmark.py
```

## Public Leaderboard (100 Industrial POs)

| Pipeline / Model | Field Accuracy | Policy Routing | Median Latency | Cost / 1,000 POs | Verdict |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Gemini 4 Hydrogen + OpsCore Policy Gates** | **99.4%** | **100.0%** | 1.8s | **$4.20** | Recommended Production Default |
| **Gemini 4 Neon + OpsCore Policy Gates** | **99.7%** | **100.0%** | 3.4s | $11.80 | High-Complexity Multi-Page Tier |
| Frontier LLM (Raw Prompt, No Policy Gates) | 93.2% | 71.0% | 2.9s | $14.50 | Unacceptable Silent Error Risk |
| Legacy Template OCR + RPA | 78.5% | 54.0% | 6.2s | $38.00 | Breaks on Format Changes |

## Contributing a Vertical Playbook
Open a PR adding a new industry dataset under `datasets/` (Healthcare Prior Auth, Commercial Insurance Claims, Legal Contracts, Grid/Field Telemetry, or Support/RevOps) with at least 20 synthetic edge-case documents and deterministic policy rules. CI runs `python benchmark.py` automatically on every PR.

---

## For Mid-Market Distributors & ERP VAR Partners (Epicor P21 · Eclipse · Infor CSD · NetSuite)

Don't take a slide deck's word for it — test our deterministic policy gates on **your own messiest customer POs or vendor AP invoices**:

- **Step 0 — Free 48-Hour 20-PO (or 20-Invoice) Shadow Eval (`external_writes=0`):** Send 20 redacted historical PDFs + a sample SKU CSV (zero ERP credentials, zero live DB access, zero AI training / `store=False`). Receive a field-by-field accuracy & margin-leakage scorecard in 48 hours.
- **Playbook #1 (Quote-to-Order):** Catches `EA` vs `PK10` pack-size traps, below-floor margins, fuzzy customer part nicknames, and stockouts before draft-only ERP staging (`ExternalPOHash` / NetSuite `externalId` duplicate protection).
- **Playbook #2 (AP 3-Way Invoice Match):** Reconciles PO ↔ Warehouse Receipt ↔ Vendor Invoice automatically, flagging unit-price and short-ship variances (`$505.50` caught on our sample discrepancy benchmark) before AP cuts the check.
- **Commercial Path:** Fixed-fee **$20,000 6-Week Design Partner Sprint** (50% kickoff / 50% Week 5 cutover conditioned on ≥98.5% accuracy) + $4,000/mo Managed Eval Retainer. **ERP VARs earn a 15% recurring co-sell/referral fee** with zero delivery drag.

*Maintained by **OpsCore Systems**. To request a 48-Hour Shadow Eval, Mutual Zero-Retention NDA, or ERP VAR co-sell intro, reach out at `founders@opscore.ai`.*
