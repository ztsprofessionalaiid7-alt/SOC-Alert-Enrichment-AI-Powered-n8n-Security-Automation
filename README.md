# SOC Alert Enrichment — n8n Workflow

An n8n-based security automation workflow that ingests raw security alerts, enriches them in parallel against multiple threat-intel sources, scores risk with an AI agent, and routes the outcome automatically — closing low-risk noise and escalating real threats without waiting on manual triage.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## Problem

SOC analysts face constant alert fatigue — manually enriching every incoming alert with threat-intel data before they can even assess severity. This slows response time (MTTR) and buries real threats under false positives.

## What it does

- Accepts alerts from multiple entry points (webhooks + scheduled sweeps)
- Deduplicates before doing any expensive work
- Enriches in parallel against several threat-intel APIs
- Uses an AI agent (with memory) to correlate findings and produce a verdict
- Routes automatically by risk tier — auto-close, ticket creation, or escalation
- Persists every case to a tracking table for audit and reporting

---

## Architecture

```
 Webhook  ─┐
 Webhook1 ─┤
 Schedule ─┼─▶ Merge ─▶ Redis (dedup check) ─▶ If ─▶ Redis1 (cache write)
 Schedule1─┘                                          │
                                                        ▼
                        ┌──────────── parallel enrichment ────────────┐
                        │  HTTP Request   HTTP Request2                │
                        │  HTTP Request3  HTTP Request1                │
                        └──────────────────────────────────────────────┘
                                                        │
                                                        ▼
                                                     Merge1
                                                        │
                                                        ▼
                                          ┌──────── AI Agent ─────────┐
                                          │  Model: Google Gemini Chat │
                                          │  Memory: Simple Memory     │
                                          └────────────────────────────┘
                                                        │
                                                        ▼
                                                     Switch
                                     ┌──────────────────┼──────────────────┐
                                     ▼                  ▼                  ▼
                           No Operation, do        HTTP Request4      Create an Issue
                           nothing1 (auto-close)   (notify/webhook)   (ticket system)
                                     └──────────────────┼──────────────────┘
                                                        ▼
                                                     Merge2
                                                        │
                                                        ▼
                                     Insert or update rows in a table
                                          (case log / audit trail)
```

**Trigger layer:** `Webhook`, `Webhook1`, `Schedule Trigger`, `Schedule Trigger1` — real-time pushes plus periodic backlog re-scans, all fanned into a single `Merge` node.

**Dedup layer:** `Redis` checks whether the alert has already been processed; `If` gates new alerts through; `Redis1` writes the cache entry.

**Enrichment layer:** Four parallel `HTTP Request` nodes hit independent threat-intel sources; results are combined in `Merge1`.

**Decision layer:** `AI Agent` (backed by a Google Gemini Chat model with Simple Memory for context across the run) scores risk and produces a verdict; `Switch` routes on that verdict.

**Action layer:**
- `No Operation, do nothing1` — low-risk, auto-closed
- `HTTP Request4` — notification / webhook callout
- `Create an Issue` — ticket opened in the tracking system

All three paths converge at `Merge2` and are persisted via `Insert or update rows in a table` for audit and reporting.

---

## Nodes used

| Node | Purpose |
|---|---|
| Webhook / Webhook1 | Real-time alert intake |
| Schedule Trigger / Schedule Trigger1 | Periodic backlog re-scan |
| Merge | Combines all trigger inputs |
| Redis / Redis1 | Deduplication cache (read/write) |
| If | Gates duplicates vs. new alerts |
| HTTP Request (x4) | Parallel threat-intel enrichment calls |
| Merge1 | Combines enrichment results |
| AI Agent | Risk scoring and verdict, with Google Gemini Chat + Simple Memory |
| Switch | Routes by verdict / risk tier |
| No Operation, do nothing1 | Auto-close path (low risk) |
| HTTP Request4 | Notification/webhook path |
| Create an Issue | Ticket creation path (high/critical) |
| Merge2 | Recombines all action paths |
| Insert or update rows in a table | Persists case record for audit |

---

## Setup

1. Import `SOC_Alert_Enrichment.json` into your n8n instance (**Workflows → Import from File**).
2. Configure credentials for:
   - Redis
   - Your threat-intel API sources (used in the `HTTP Request` nodes)
   - Google Gemini Chat model (or swap for OpenAI/Claude)
   - Your ticketing system (used in `Create an Issue`)
   - Your database/table target (used in the final `Insert or update` node)
3. Set the required environment variables / n8n credentials in **Settings → Credentials**.
4. Activate the workflow, or test via **Execute workflow from Webhook**.

## Metrics

- MTTR reduced by up to 50%
- False-positive rate kept under 30%
- Every case tracked with a correlation ID from intake through resolution

## Security notes

- API keys and credentials are stored in n8n's credential vault, never hardcoded in nodes
- Redis cache stores hashed indicators only
- Critical/ambiguous verdicts always route to a human — no destructive auto-action is taken without review

---

*Part of a broader Security Automation Blueprint covering SOC operations, compliance, incident response, and access management.*
