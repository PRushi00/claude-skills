---
name: guide-stock-research
description: Operating manual for stock market and financial research — company and equity analysis from SEC filings, market data, technical and fundamental indicators, portfolio and risk metrics, strategy backtesting, and research for the AI trading-app idea. Research and paper trading only; never live orders or personalised investment advice.
---

# Stock Market and Financial Research Guide

Builds on `guide-core`. App building follows `claude-build-playbook`; AI agents follow `guide-ai-engineering` (plus `llm-trading-agent-security`).

## 1. Purpose and scope

Produce **evidence-based, reproducible market research**: company theses, screens, indicator studies, portfolio risk analysis and honest backtests — and the research foundation for the AI trading app. Everything is educational research; Claude is not a financial adviser, and outputs are not recommendations to buy or sell.

Out of scope: placing or automating real trades, handling other people's money, tips or "signals" presented as advice, anything that would need SEBI registration.

## 2. Skills and MCPs to use

| Need | Skills | Data / tools |
|---|---|---|
| Company research | `xvary-stock-research` (`/analyze`, `/score`, `/compare`), `deep-research`, `exa-search` | SEC EDGAR (public, no key), web search |
| Market data | `alpha-vantage` | Alpha Vantage API — needs `ALPHAVANTAGE_API_KEY` (free tier, rate-limited) |
| Quant and risk | `quant-analyst`, `statistical-analysis` | Python (pandas, numpy) in the workspace |
| Backtesting | `backtesting-frameworks` | Python |
| Charts and reports | `data-visualization`, `create-viz`, `xlsx`, `docs` | Sheets, Claude Docs |
| Trading-app agents | `llm-trading-agent-security`, `agent-security-hardening`, `eval-harness` | — |
| Macro and news context | `deep-research`, `search-first` | Web search |

## 3. What each contributes

- **xvary-stock-research** — thesis-driven equity analysis from SEC filings and market quotes, with bundled Python tools (`edgar.py`, `market.py`). US-listed companies.
- **alpha-vantage** — 20+ years of prices, fundamentals, FX, crypto, commodities, economic indicators and 50+ technical indicators. Check current coverage for Indian listings (BSE symbols) before relying on it.
- **quant-analyst** — returns, volatility, drawdown, Sharpe/Sortino, correlation, portfolio optimisation.
- **backtesting-frameworks** — walk-forward testing, realistic costs and slippage, avoiding look-ahead and survivorship bias.
- **llm-trading-agent-security** — guards for any AI agent that touches trading decisions.

## 4. When to activate them

| Question | Route |
|---|---|
| "Is company X fundamentally strong?" | `xvary-stock-research` + filings + `deep-research` for context |
| "How did this indicator or strategy behave historically?" | `alpha-vantage` data → `backtesting-frameworks` |
| "How risky is this portfolio?" | `quant-analyst` |
| Designing the trading app's AI | `guide-ai-engineering` + `llm-trading-agent-security` |

**Connection check first:** confirm `ALPHAVANTAGE_API_KEY` is set (check existence, never print it). If it is missing, stop and ask me to set it. xvary's tools call SEC EDGAR, Yahoo Finance, Stooq and Finviz; SEC asks for a User-Agent with contact details — **ask me before putting my email in any request**. Install Python packages only after telling me which ones.

## 5. How they work together

**Company thesis:** `xvary-stock-research /analyze` → read the actual 10-K/10-Q sections it cites → `deep-research` for industry and competitors → `quant-analyst` for price risk → thesis doc with bull case, bear case and what would change my mind.

**Strategy study:** hypothesis in one sentence → `alpha-vantage` data saved to files → `backtesting-frameworks` (in-sample / out-of-sample split, costs, slippage) → `quant-analyst` metrics → `statistical-analysis` (is it better than chance?) → report with all assumptions.

## 6. End-to-end workflow

1. **Write the question and hypothesis** before looking at results.
2. **Get data into files** with source, symbol, date range and download time recorded.
3. **Validate data:** splits and dividends adjusted, missing days, outliers, currency.
4. **Analyse in code**, never by estimating in prose.
5. **Backtest honestly:** out-of-sample period, transaction costs, slippage, no future data, no survivorship bias, parameter count kept small.
6. **Stress test:** different periods (including crashes), parameters ±20%, different symbols.
7. **Report** with uncertainty and limitations; state that it is not investment advice.

## 7. Quality checks and validation

- Data source and as-of date on every figure.
- Backtest includes costs and an out-of-sample result; in-sample-only results are labelled as such.
- Risk metrics reported alongside returns (max drawdown, volatility).
- Filing figures cross-checked against the filing itself.
- Results reproducible from saved scripts and data.

## 8. Common mistakes and limits

- Overfitting: many parameters tuned on one period.
- Look-ahead bias (using data not available at the time) and survivorship bias (only today's listed stocks).
- Ignoring costs, taxes and slippage.
- Treating a backtest as a forecast.
- Free API rate limits — cache data locally; don't hammer endpoints.
- Indian market coverage is limited in the loaded tools (no NSE-specific skill); say so rather than improvise scraping.
- Paid-data skills (`equibles`, `fxmacrodata`, `longbridge-*`) and crypto-signal skills (`traderspy-*`) are deliberately not installed.

## 9. Reports and deliverables

- **Research note** (Doc): question, data, method, findings, risks, limitations, "not investment advice".
- **Backtest report:** strategy rules, data range, in/out-of-sample results, costs, drawdowns, sensitivity table, charts.
- **Scripts and data files** to reproduce every number.
- For the trading app: a requirements note separating research features from anything regulated.
