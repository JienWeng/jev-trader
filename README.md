# jev-trader

A paper-trading research system for mean-reversion and CEX–DEX statistical arbitrage, with Jev used as a typed strategy-policy decision layer.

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

## Initial architecture

- **Market state:** normalized Binance level-2 snapshots and DEX pool state.
- **Policy:** TypeSafe Jev adapter, returning validated `JevDecision` values.
- **Risk:** deterministic hard limits in `jev_trader.risk`.
- **Execution:** planned Hummingbot integration for Binance and DEX connectivity.
- **Research:** planned replay/backtest harness for order-book data.

## Development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
pytest
ruff check .
```

## Planned milestones

1. Market-state schemas and deterministic risk gates.
2. Binance L2 capture and replay.
3. Hummingbot paper adapters for Binance and one DEX.
4. TypeSafe Jev workflow adapter and confidence calibration.
5. Cost-inclusive mean-reversion backtesting.
6. Paper execution and operational kill switches.

No leverage increase or live trading is planned until replay and paper results demonstrate stable, cost-inclusive behavior.

## Licence

Released under the [MIT License](LICENSE).
