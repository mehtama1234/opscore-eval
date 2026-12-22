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
*Maintained by **OpsCore Deployment Partners**. For hosted HITL review desks, signed NetSuite/Epicor connectors, RBAC, and 6-week Forward-Deployed Engineering sprints, reach out at `founders@opscore.ai`.*
