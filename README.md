# SOMUROBO Crypto Calculation MCP Server (`somurobo-crypto-calc-mcp`)

**Deterministic, read-only, non-custodial crypto analytics & India VDA tax calculation server for AI agents (Claude Desktop, Cursor, n8n, and MCP-compatible clients).**

- **Live Hosted Endpoint (MCPize):** https://mcpize.com/mcp/somurobo-crypto-calc-mcp
- **Streamable HTTP Endpoint:** `https://somurobo-crypto-calc-mcp.mcpize.run` (`Authorization: Bearer YOUR_API_KEY`)
- **Pricing (MCPize):** `$9/month` (`SOMUROBO Crypto Starter`, 1,500 requests/month, 20 req/min) or `$29/month` (`SOMUROBO Crypto Pro`, 10,000 requests/month, 60 req/min). Select the current plan on the [MCPize listing](https://mcpize.com/mcp/somurobo-crypto-calc-mcp).
- **Glama discovery:** [SOMUROBO Crypto Calculation MCP Server](https://glama.ai/mcp/connectors/online.somurobo/crypto-calc-mcp). Paid subscriptions are available through MCPize.
- **Safety Posture:** `readOnlyHint: true`, `openWorldHint: false`, `destructiveHint: false`, `idempotentHint: true`. Zero live exchange orders, zero wallet private keys, zero network data redistribution.

> **Mandatory Disclaimer:** All outputs—including India Virtual Digital Asset (VDA) Section 115BBH / Section 194S calculations, Schedule VDA CSV exports, FIFO PnL, risk metrics, and paper simulations—are **provisional, informational, and educational calculation tools only**. They do **not** constitute tax, legal, accounting, or financial advice. Verify all filings with a qualified Chartered Accountant (CA) or licensed advisor.

## Why India VDA Tax & Deterministic Crypto Math?

Standard LLMs hallucinate floating-point arithmetic, misapply FIFO cost-basis lots across multiple exchanges, and frequently get India's Virtual Digital Asset (VDA) tax rules wrong (such as deducting trading losses or exchange fees against taxable income, or missing the 4% Health & Education Cess and Section 194S 1% TDS AIS reconciliation).

`somurobo-crypto-calc-mcp` offloads all math to deterministic, BigInt fixed-point calculation engines so AI agents return reproducible, audit-ready numbers every time.

## All 8 Verified MCP Tools

| # | Tool Name | Purpose | Required Inputs |
|---|---|---|---|
| 1 | `crypto_india_vda_tax` | Indian Income-tax Act s.115BBH (30% + 4% cess), s.194S (1% TDS), AIS reconciliation, and Schedule VDA CSV export | `transfers` (optional: `taxYear`, `aisRecords`, `defaultInrFxRate`) |
| 2 | `crypto_pnl_fee_calculator` | Exact BigInt fixed-point FIFO realized PnL, quote fee breakdown, and open cost-basis lots across multi-exchange trades | `trades` (optional: `options`) |
| 3 | `crypto_reconcile_fifo` | Reconcile deduplicated multi-exchange FIFO trade ledger against venue-reported Spot wallet balances | `trades`, `balances` |
| 4 | `crypto_portfolio_summary` | Mark-only Spot portfolio valuation using explicit bridge/reverse quotes from user-supplied balances and prices | `snapshot`, `prices`, `metadata`, `forward` |
| 5 | `crypto_multi_exchange_analytics` | Multi-exchange trading dispersion, fee burden, historical VaR/volatility, and cross-asset return correlation | `trades` (optional: `priceSeriesByAsset`) |
| 6 | `crypto_backtest_engine` | Chronological 70/30 holdout research backtest across 5 explainable indicator models on user-supplied closed OHLCV bars | `symbol`, `bars` |
| 7 | `crypto_risk_analyzer` | Pre-trade paper risk sizing, historical VaR95/Expected Shortfall 95, stress shocks, correlation matrix, and pivot-confirmed R:R levels | Any of `preTrade`, `bars`, `series`, `stress`, `rrPlan` |
| 8 | `crypto_paper_simulator` | Deterministic virtual spot-long paper trading simulator (`VIRTUAL_PAPER_ONLY`, `realMoneyUsed: false`) | Optional `startingUSDT`, `actions`, `ledger` |

## Verified Synthetic Example (`crypto_india_vda_tax`)

Input: `0.08 BTC` sold at `$68,000` (`INR FX 85.00`, `costOfAcquisitionINR: "408000"`, `aisRecords: [{ "tdsAmountINR": "4624" }]`).

Verified output summary:
- `totalConsiderationINR`: `"462400"`
- `provisionalTaxableVdaIncomeINR`: `"54400"`
- `provisional30PercentTaxINR`: `"16320"` (Section 115BBH)
- `provisional4PercentCessINR`: `"652.8"` (4% Cess)
- `totalProvisionalTaxINR`: `"16972.8"`
- `estimated1PercentTdsINR`: `"4624"` (Section 194S; `aisReconciliation.status: "MATCHED"`)
- `netTaxPayableProvisionalINR`: `"12348.8"`
- Plus CSV-injection-safe `scheduleVdaCsv` export.

## Quick Connect

- **MCPize Hosted (Claude Desktop, Cursor, VS Code, Windsurf):** Subscribe at https://mcpize.com/mcp/somurobo-crypto-calc-mcp and connect via Streamable HTTP (`https://somurobo-crypto-calc-mcp.mcpize.run`) with `Authorization: Bearer YOUR_API_KEY`.
- **n8n AI Agent:** Add an **MCP Client Tool** node with HTTP Streamable transport pointing to `https://somurobo-crypto-calc-mcp.mcpize.run` and Header Auth (`Authorization: Bearer YOUR_API_KEY`).

## Maintainer & Commercial Services
- **Author:** Ripunjay Prakash Bajpai — SOMUROBO
- **Hosted MCP Server:** https://mcpize.com/mcp/somurobo-crypto-calc-mcp
- **B2B Automation & Engineering Services (n8n, Python/FastAPI, MCP):** https://payhip.com/SOMUROBO | https://www.linkedin.com/services/page/194a703498006a5329/
