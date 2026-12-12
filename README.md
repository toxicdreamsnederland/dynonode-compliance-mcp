# DynoNode Compliance MCP — WCAG 2.2 AA, US ADA, EU EAA & EU AI Act

[![toxicdreamsnederland/dynonode-compliance-mcp MCP server](https://glama.ai/mcp/servers/toxicdreamsnederland/dynonode-compliance-mcp/badges/score.svg)](https://glama.ai/mcp/servers/toxicdreamsnederland/dynonode-compliance-mcp)

[![WCAG 2.2 AA Checked](https://wcag.dynonode.com/badge/wcag.svg?domain=wcag.dynonode.com)](https://wcag.dynonode.com)
[![EU AI Act Classified](https://aiact.dynonode.com/badge/aiact.svg?tier=art50)](https://aiact.dynonode.com)

Deterministic **Remote Streamable-HTTP MCP Server** (`MCP 2025-11-25`), **CLI**, and **GitHub Action** for developers, SaaS teams, and web agencies.

---

## 1. Zero-Install Remote MCP Setup (Cursor, Claude, Windsurf, VS Code)

Connect directly over HTTPS with zero local binaries or API keys:

```json
{
  "mcpServers": {
    "dynonode-compliance": {
      "url": "https://pay.dynonode.com/mcp"
    }
  }
}
```

### 10 Available MCP Tools (`https://pay.dynonode.com/mcp`, v6.1.0)
1. `scan_site_readiness` — Live WCAG 2.2 Level AA, US ADA Title III, EU EAA, `/llms.txt`, and Schema.org JSON-LD audit (5 free scans per 24h per IP; 6th call returns `HTTP 402` upgrade details).
2. `classify_eu_ai_act_risk` — Deterministic EU AI Act (Regulation (EU) 2024/1689) risk-tier classification (Art. 5 Prohibited, Annex III High-Risk, Art. 50 Transparency, Art. 4 AI Literacy).
3. `check_country_compliance_obligations` — Statutory accessibility, official-language, and AI disclosure mandates across 82 markets (ADA, EAA, BFSG, RGAA, Loi 96, AODA, DDA).
4. `verify_withdrawal_compliance` — Cross-border VAT/GST rates, EU B2B reverse-charge, digital withdrawal waivers (BW 6:230p / EU Dir. 2011/83 Art. 16(m)), and Stripe Adaptive Pricing rules.
5. `estimate_llm_agent_cost` — Multi-turn prompt-cache & 200k-context-cliff FinOps estimator across `Gemini 4 Argon`, `Gemini 4 Carbon`, `Claude Opus 5.5`, `Claude Sonnet 5.5`, `Claude Haiku 5.5`, and `Grok 4.7 Heavy`.
6. `get_dynonode_catalog` — Verified EUR SKUs, USD estimates, and hard numeric usage caps.
7. `recommend_dynonode_solution` — Goal- and budget-aware SKU selector with explicit ROI rationale.
8. `get_instant_checkout_link` — Resolves a buyer-initiated EUR Stripe Checkout URL for self-serve activation.
9. `generate_b2b_instant_quote` — Persists an official 30-day multi-currency B2B commercial quote with optional PO# and Tax/VAT ID.
10. `get_order_fulfillment_status` — Read-only lookup for completed order fulfillment, license/download readiness, active quotes, and saved compliance audits.

Lightweight 2-tool webhook mirror: `https://wcag.dynonode.com/mcp` (`audit_url_wcag22`, `classify_eu_ai_act`).

## 2. CI/CD GitHub Action (Fail PRs on Accessibility Regressions)

```yaml
name: Accessibility Gate
on: [push, pull_request]
jobs:
  wcag-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: toxicdreamsnederland/dynonode-compliance-mcp@main
        with:
          url: 'https://your-staging-or-prod-site.com'
          min_score: '80'
```

## 3. CLI Usage (`npx`)

```bash
npx -y github:toxicdreamsnederland/dynonode-compliance-mcp audit https://example.com
npx -y github:toxicdreamsnederland/dynonode-compliance-mcp ai-act "Customer support AI chatbot on EU SaaS"
```

## Self-Serve Toolkits & Audits (Centrale Stripe Kassa)
- **A11y Sentinel (Free 1-URL Scan · €29 50-Page Batch Audit):** [https://wcag.dynonode.com](https://wcag.dynonode.com)
- **EU AI Act Sentinel (Free Classifier · €49 Conformity Dossier):** [https://aiact.dynonode.com](https://aiact.dynonode.com)
- **SQLPulse MCP (PostgreSQL EXPLAIN, Schema & Migration MCP):** [https://sqlpulse.dynonode.com](https://sqlpulse.dynonode.com)
- **CRAGuard (EU Cyber Resilience Act SBOM & CVE MCP):** [https://craguard.dynonode.com](https://craguard.dynonode.com)
- **Documentation & All Tools:** [https://mcp.dynonode.com](https://mcp.dynonode.com) · [https://www.dynonode.com/tools/](https://www.dynonode.com/tools/)
