# AgentGuard Kit — Stop Runaway AI Agents & Prove Client ROI

[![Get AgentGuard Pro Kit on Gumroad](https://img.shields.io/badge/Get_AgentGuard_Pro_Kit-$49_Solo_%2F_$89_Agency-ff90e8?style=for-the-badge&logo=gumroad&logoColor=black)](https://howardk1.gumroad.com/l/agentguard-pro-kit)
[![n8n Ready](https://img.shields.io/badge/n8n-Ready_to_Import-ea4b71?style=for-the-badge)](free-templates/)
[![Zero Dependencies](https://img.shields.io/badge/Node.js_22_%2B_Supabase-Zero_Dependencies-10b981?style=for-the-badge)](https://howardk1.gumroad.com/l/agentguard-pro-kit)

**Zero-dependency n8n + Supabase LLM Budget Circuit Breaker, Webhook Dead-Letter Queue (DLQ), MCP Guardrail Proxy & White-Label Agency ROI Dashboard.**

> One infinite AI Agent loop can burn **$500+ in LLM credits overnight** and silently drop hundreds of client webhooks. **AgentGuard** gives n8n builders and AI automation agencies hard atomic spend caps, exponential-backoff webhook recovery, and a **one-click white-label ROI portal** that justifies your monthly retainers.

👉 **[Download AgentGuard Pro Kit on Gumroad ($49 Solo / $89 Agency Unlimited) ↗](https://howardk1.gumroad.com/l/agentguard-pro-kit)**

---

## Why Agencies & Builders Use AgentGuard

- **Hard Concurrency-Safe Spend Caps:** PostgreSQL `SELECT ... FOR UPDATE` row locking (`consume_budget_atomic()`) guarantees 50 parallel n8n or MCP requests can never race past a client's daily/monthly budget.
- **Zero Lost Webhooks:** Automatic Dead-Letter Queue (DLQ) with exponential backoff (`2m -> 4m -> 8m -> 16m -> 32m`) recovers OpenAI, HubSpot, and Stripe `429`/`503` failures without manual intervention.
- **White-Label Client ROI Portal:** Swap client logo, brand hex color, and retainer fee in 10 seconds to show clients exactly how much runaway LLM spend you blocked and how many labor hours your automations saved.
- **Zero External Dependencies:** Pure n8n JSON workflows, standard Supabase SQL, Node.js 22 built-ins, and a single-file offline-ready HTML dashboard.

---

## Free Open-Source Starter Pack (`free-templates/`)

Import directly into your n8n instance (self-hosted or n8n Cloud) — zero hardcoded keys:

| Template | File | What It Solves |
| :--- | :--- | :--- |
| **#01 LLM Budget Circuit Breaker** | [`01_llm_budget_circuit_breaker.json`](free-templates/01_llm_budget_circuit_breaker.json) | Estimates token spend per call, enforces daily USD cap, trips circuit breaker with HTTP `429`, and fires instant Slack/Webhook alerts. |
| **#02 Webhook DLQ & Auto-Retry** | [`02_webhook_dlq_auto_retry.json`](free-templates/02_webhook_dlq_auto_retry.json) | Captures failed n8n executions via `Error Trigger`, stores payloads in Supabase DLQ, and replays them on an exponential backoff schedule. |
| **#03 Multi-ATS GTM Signal Pipeline** | [`03_multi_ats_gtm_enrichment_pipeline.json`](free-templates/03_multi_ats_gtm_enrichment_pipeline.json) | Automated daily B2B prospecting workflow powered by [**Multi-ATS Hiring & GTM Signals on Apify**](https://apify.com/howardkung/multi-ats-hiring-signals-api-zero-pii) — extracts Greenhouse/Lever/Ashby/Workable hiring velocity & 60+ tech stack signals at **0 LLM cost**. |

---

## Upgrade to AgentGuard Pro Kit (`$49` Solo / `$89` Agency Unlimited)

Free n8n static-data counters can race under heavy parallel webhooks and don't include a client-facing ROI portal. **AgentGuard Pro Kit** upgrades your stack into a **retainer-closing agency asset**:

| Feature | Free Starter Pack (`$0`) | Pro Solo License (`$49` one-time) | Pro Agency Unlimited (`$89` one-time) |
| :--- | :---: | :---: | :---: |
| 3 Production n8n Starter Templates | Yes | Yes | Yes |
| Multi-ATS GTM Enrichment Pipeline (Apify) | Yes | Yes | Yes |
| **Supabase `consume_budget_atomic()` (`FOR UPDATE` Row Lock)** | — | Yes | Yes |
| **Multi-Tenant Schema (`tenants`, `agent_budgets`, `execution_logs`, `dead_letter_queue`)** | — | Yes (1 Workspace) | **Unlimited Client Workspaces** |
| **Node.js 22 MCP & LLM Guardrail Proxy (`HTTP 429` / `JSON-RPC -32029`)** | — | Yes | Yes |
| **One-Click White-Label Client ROI Dashboard (`index.html`)** | — | Internal Use | **Full Commercial Client Resell / White-Label Rights** |
| Print-Ready Monthly Executive PDF + CSV Audit Export | — | Yes | Yes |
| Automated 2-Second Local Test Suite (`npm test`) | — | Yes | Yes |

### 🚀 **[Get Instant Access to AgentGuard Pro Kit on Gumroad ↗](https://howardk1.gumroad.com/l/agentguard-pro-kit)**

---

## Companion Zero-Browser B2B & Financial Signal APIs (Live on Apify)

Supercharge your n8n pipelines with our 5 production-grade, **Zero-PII** signal APIs (with `$0` Zero-Charge Protection when no signals match):

1. [**Multi-ATS Hiring & GTM Signals**](https://apify.com/howardkung/multi-ats-hiring-signals-api-zero-pii) — Normalize Greenhouse, Lever, Ashby & Workable open roles + 60+ tech-stack tags.
2. [**Company DNS, Email-Auth & Tech-Stack Signals**](https://apify.com/howardkung/company-dns-email-auth-tech-stack-signals-zero-pii) — Detect MX providers, Proofpoint/Mimecast cold-email gateways, DMARC/SPF, and Vanta/Drata Trust Centers.
3. [**US Startup Funding Signals (SEC Form D API)**](https://apify.com/howardkung/sec-form-d-funding-signals) — Real-time newly funded US operating startups directly from SEC EDGAR Form D XML.
4. [**Shopify & WooCommerce Store & App-Stack Detector**](https://apify.com/howardkung/ecommerce-store-app-intel-api-zero-pii) — Detect 60+ DTC e-commerce apps/pixels, SKU counts, and pricing tiers without headless browsers.
5. [**SEC Form 4 Insider Cluster-Buy Radar**](https://apify.com/howardkung/sec-form4-insider-cluster-buys-api-zero-pii) — Verified Code `'P'` open-market C-suite & Director stock purchases from SEC EDGAR.

---

## License

Free starter workflows in `free-templates/` are MIT licensed. Commercial multi-tenant and white-label client distribution rights for the Pro SQL schema, MCP Guardrail Proxy, and White-Label ROI Portal are granted via the [**AgentGuard Pro Kit License**](https://howardk1.gumroad.com/l/agentguard-pro-kit).
