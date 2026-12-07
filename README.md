<p align="center"><img src="docs/banner.svg" alt="jev-trader: paper-trading research for CEX-DEX statistical arbitrage with a typed decision layer and a deterministic risk gate" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Pydantic-v2-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic v2">
  <img src="https://img.shields.io/badge/websockets-15-4B8BBE?style=flat-square" alt="websockets 15">
  <img src="https://img.shields.io/badge/licence-MIT-green?style=flat-square" alt="MIT licence">
  <img src="https://img.shields.io/badge/status-paper%20trading%20only-22c55e?style=flat-square" alt="Status: paper trading only">
  <img src="https://img.shields.io/github/last-commit/JienWeng/jev-trader?style=flat-square" alt="Last commit">
</p>

# jev-trader

A paper-trading research system for mean-reversion and CEX–DEX statistical arbitrage, with Jev used as a typed strategy-policy decision layer.

The system captures public order books from Binance and Hyperliquid, measures the cost-inclusive edge between the two venues, asks a policy for a typed decision and passes every proposal through a deterministic local risk gate before a paper broker books anything. It never creates or submits real orders.

## At a glance

| | |
|---|---|
| **Venues** | Binance spot L2 depth stream and Hyperliquid L2 book, both public |
| **Decision layer** | TypeSafe Jev adapter, a rule-based baseline, or a safe default that always returns `NO_TRADE` |
| **Risk** | Deterministic hard limits in `RiskLimits` (`models.py`), applied in `risk.py` |
| **Execution** | Paper broker only (`BacktestPortfolio`); live order submission is not implemented |
| **CLI** | `capture`, `backtest` and `compare` commands (`cli.py`) |
| **Quality** | 37 tests pass; `ruff check .` is clean |

## Key result

There are no trading results yet. No replay, backtest or paper-trading output is committed (captured `data/*.jsonl` files are git-ignored), so this section reports status, not performance.

- The test suite passes: 37 tests, and `ruff check .` is clean.
- The risk gate's default hard limits (`RiskLimits` in `models.py`) are: data no older than 1,000 ms, net edge of at least 8 bps, confidence of at least 0.65, risk score of at least 0.60, spread no wider than 30 bps and leverage of at most 2x.
- Jev does not set the edge. The pipeline replaces Jev's `expected_edge_bps` with the net edge measured from executable venue quotes, after CEX fee, DEX fee and gas (`pipeline.py`, `arb.py`).
- The TypeSafe Jev policy needs `TYPESAFE_API_KEY`. Without it, the default policy always returns `NO_TRADE`. Live order submission is not implemented.

## Safety boundary

Jev proposes a typed strategy decision using Choice, Score, Noul, and confidence outputs. It does not create or submit orders. A deterministic local risk gate can veto every non-`NO_TRADE` decision for stale data, insufficient edge, low confidence, excessive spread, weak risk score, or excessive leverage.

The initial project is paper-trading only. Live credentials and live order submission are intentionally not implemented.

## Decision flow

How one replay tick moves through the code (`runner.py`, `arb.py`, `pipeline.py`, `risk.py`):

```mermaid
flowchart TD
  A["Market data<br/>Binance L2 book and Hyperliquid L2 book"] --> B["evaluate_cex_dex<br/>paper fills in both directions<br/>net edge = gross edge minus CEX fee, DEX fee and gas"]
  B -->|"not executable: clock skew over 1,000 ms, thin depth or net edge under 8 bps"| X["Skip tick"]
  B -->|"best executable direction"| C["MarketState with ArbitrageContext"]
  C --> D["Jev proposes a typed JevDecision<br/>TypeSafe Jev, rule baseline or safe default<br/>never an order"]
  D --> E["expected_edge_bps replaced by measured net edge"]
  E --> F{"Deterministic risk gate<br/>NO_TRADE skips the checks<br/>otherwise veto on stale data, low edge,<br/>low confidence, low risk score,<br/>wide spread or excess leverage"}
  F -->|"any check fails"| V["Veto, no fill"]
  F -->|"approved"| P["Paper broker<br/>BacktestPortfolio books both legs with fees"]
```

Known gap: the gate approves a `NO_TRADE` decision without checks, and `runner.py` books a paper fill for any approved evaluation. So a `NO_TRADE` proposal on an executable opportunity still fills in replay. Fix this before trusting replay results.

## Module map

How the CLI commands use the package (`cli.py`, `capture.py`, `datasets.py`, `benchmark.py`, `report.py`):

```mermaid
flowchart LR
  subgraph CAP["capture"]
    BN["binance.py<br/>depth stream and snapshot,<br/>resync on gaps"]
    HL["hyperliquid.py<br/>L2 book"]
    CW["capture.py<br/>writes BacktestTick JSONL"]
    BN --> CW
    HL --> CW
  end
  CW --> DS["datasets.py<br/>read ticks"]
  DS --> RN["runner.py<br/>BacktestRunner"]
  RN --> PL["pipeline.py + risk.py"]
  PL --> BT["backtest.py<br/>BacktestPortfolio, equity curve"]
  BT --> RP["report.py<br/>JSON report"]
  DS --> BM["benchmark.py<br/>baseline versus Jev on one replay"]
  BM --> RP
```

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
pytest
ruff check .
```

Capture a short sample of public market data, then replay it through the paper broker with the safe default policy:

```bash
mkdir -p data
python -m jev_trader capture --symbol BTCUSDT --coin BTC --duration 60 --output data/capture.jsonl
python -m jev_trader backtest data/capture.jsonl --report report.json --policy safe
python -m jev_trader compare data/capture.jsonl --report compare.json --policy safe
```

`--policy typesafe` uses the TypeSafe Jev adapter and needs `TYPESAFE_API_KEY`.

## Project structure

```text
jev-trader/
├── src/jev_trader/
│   ├── cli.py, __main__.py        capture, backtest and compare commands
│   ├── binance.py, hyperliquid.py venue order-book clients
│   ├── capture.py, datasets.py    record and read replay ticks (JSONL)
│   ├── models.py                  typed market state, decisions and risk limits
│   ├── orderbook.py               features from one L2 snapshot
│   ├── arb.py                     cost-inclusive CEX-DEX opportunity evaluation
│   ├── signal.py                  mean-reversion candidate and cost estimate
│   ├── jev_policy.py              policy protocol and safe default
│   ├── typesafe_policy.py         TypeSafe Jev adapter
│   ├── baseline.py                rule-based comparison policy
│   ├── pipeline.py, risk.py       decision pipeline and deterministic risk gate
│   ├── runner.py                  replay loop (BacktestRunner)
│   ├── replay.py                  replayable market-event envelopes
│   ├── backtest.py, paper.py      paper portfolio and fills
│   └── benchmark.py, report.py    policy comparison and reports
├── tests/                         37 tests across 14 files
├── pyproject.toml
└── uv.lock
```

## Initial architecture

- **Market state:** normalised Binance level-2 snapshots and DEX pool state.
- **Policy:** TypeSafe Jev adapter, returning validated `JevDecision` values.
- **Risk:** deterministic hard limits in `jev_trader.risk`.
- **Execution:** planned Hummingbot integration for Binance and DEX connectivity.
- **Research:** planned replay/backtest harness for order-book data.

## Planned milestones

1. Market-state schemas and deterministic risk gates.
2. Binance L2 capture and replay.
3. Hummingbot paper adapters for Binance and one DEX.
4. TypeSafe Jev workflow adapter and confidence calibration.
5. Cost-inclusive mean-reversion backtesting.
6. Paper execution and operational kill switches.

No leverage increase or live trading is planned until replay and paper results demonstrate stable, cost-inclusive behaviour.

## Tech stack

- **Language:** Python 3.11+
- **Models and validation:** Pydantic v2
- **Market data:** `websockets` 15 for the Binance and Hyperliquid streams
- **Development:** pytest, ruff, mypy (strict), uv lock file

## Licence

Released under the [MIT License](LICENSE).
