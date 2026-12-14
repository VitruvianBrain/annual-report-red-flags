# Annual Report Red Flags — an AI skill for Indian market filings

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![standard](https://img.shields.io/badge/standard-source%20first-111111)](./documentation/the-standard.md)
[![docs](https://img.shields.io/badge/docs-documentation%2F-0EA5E9)](./documentation/quickstart.md)

> **Forensic-style red-flag read of an Indian listed company's annual report: accounts, governance, related parties — questions, not verdicts.**

Generic chat invents numbers, buries red flags, and drifts into soft advice. This skill locks the agent to: **official document only → cite every figure → weak points first → no verdict.**

**Author:** Abhilash Rathod — trade surveillance and compliance, NISM PGDM (Securities Markets) · [abhilashrathod.com](https://abhilashrathod.com)

---

## About

**Annual Report Red Flags** is an [Agent Skill](https://github.com/vercel-labs/skills) for a **forensic-style checklist read** of an Indian listed company’s **annual report** — accounting signals, governance, related parties — framed as **questions to check**, never as “fraud” claims.

### Problem it solves
Unconstrained chat jumps to scandal language, skips auditor notes, or invents ratios. This skill puts flags first, cites pages, and marks mismatches as **needs a check** until a person reads the page.

### What this repo is
- One runnable skill: [`skills/annual-report-red-flags/SKILL.md`](./skills/annual-report-red-flags/SKILL.md)
- Focus areas: auditor report / CARO / IFC, notes, related parties, cash flow, governance — with bank/NBFC/insurer limits called out
- Worked example under [`examples/`](./examples/)
- Shared Market Skills rules in [`shared/`](./shared/)

### Who it is for
Learners and personal researchers reading Indian annual reports with an agent. Educational only. Not a fraud opinion. Not SEBI-registered research. Personal project — not related to any employer.

### What you should attach
The official annual report PDF (company site or BSE/NSE). More years help; the skill proceeds with what you give and says when more years would help.

### Install
```bash
npx skills add VitruvianBrain/annual-report-red-flags
```
Then restart the agent, attach the report, and run `/annual-report-red-flags`.

Part of the **Market Skills** set (six separate repos, same standard). See sibling links below.

## What you give / what you get

| Give it | You get |
|---|---|
| An annual report PDF | Accounting, governance and related-party flags with page cites |

Runnable skill: [`skills/annual-report-red-flags/SKILL.md`](./skills/annual-report-red-flags/SKILL.md) · Worked example: [`examples/annual-report-red-flags.md`](./examples/annual-report-red-flags.md)

---

## Install

```bash
npx skills add VitruvianBrain/annual-report-red-flags
```

From a clone: `bash tools/install-skill.sh`

Then restart the agent, attach the official PDF, and run `/annual-report-red-flags` (or ask it to use **annual-report-red-flags**).

Claude.ai: zip `skills/annual-report-red-flags` → Settings → Capabilities → Skills → upload.

Full paths: **[documentation/install.md](./documentation/install.md)**.

---

## Quickstart

```text
1. npx skills add VitruvianBrain/annual-report-red-flags
2. Attach the official filing
3. /annual-report-red-flags
4. Spot-check one cited page
```

More: **[documentation/quickstart.md](./documentation/quickstart.md)**.

---

## How it works

1. **Gate** — refuse news blogs and wrong document types.
2. **Read** — only the attached / official source.
3. **Cite** — page or paragraph; label calculations.
4. **Surface risk first.**
5. **No verdict** — educational disclaimer last.

Deep dive: [how-it-works.md](./documentation/how-it-works.md) · [when-to-use.md](./documentation/when-to-use.md) · [the-standard.md](./documentation/the-standard.md)

---

## The standard

1. **Source first** — official document only. No figures from memory.
2. **Cited** — page or paragraph on every number.
3. **Weak points first** — flags and status before the story.
4. **No verdict** — no buy / sell / subscribe / tender / switch; no price targets.
5. **Plain words** — each term explained once, in time order.
6. **Check, not error** — mismatches wait for a human page read.

---

## Sibling skills

Same standard, separate repos (install only what you need):

| Skill | Repo |
|---|---|
| [IPO Breakdown](https://github.com/VitruvianBrain/ipo-breakdown) | `ipo-breakdown` |
| [SEBI Order Decoder](https://github.com/VitruvianBrain/sebi-order-decoder) | `sebi-order-decoder` |
| [Earnings Promise Tracker](https://github.com/VitruvianBrain/earnings-promise-tracker) | `earnings-promise-tracker` |
| [Corporate Action Explainer](https://github.com/VitruvianBrain/corporate-action-explainer) | `corporate-action-explainer` |
| [MF Factsheet Reader](https://github.com/VitruvianBrain/mf-factsheet-reader) | `mf-factsheet-reader` |

---

## Disclaimer

See [DISCLAIMER.md](./DISCLAIMER.md). Education only. Not investment, tax or legal advice. Not research recommendations or investment advice under the SEBI (Research Analysts) or (Investment Advisers) Regulations. Author is not a SEBI-registered RA or IA. Personal project — not related to any employer.

## License

MIT — see [LICENSE](./LICENSE).
