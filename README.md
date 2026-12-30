# trading-bot

[![CI](https://github.com/card0re/trading-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/card0re/trading-bot/actions/workflows/ci.yml)

A futures bot for Binance USDT-M, written in Go, and the backtests I used to check its strategies.

**None of the strategies proved profitable.** The bot runs on testnet by default. Don't point it at real money.

## What I tested

Parameters were picked on older history, then checked on later data they hadn't seen, split into several periods, with trading fees included.

| Strategy | Result | Code |
|---|---|---|
| Breakout, long and short | Lost money in every unseen period | `cmd/tune` |
| Momentum rotation: long the strongest coins, short the weakest | Looked good at first, failed on a longer test | `cmd/rotation` |
| Pairs trading | Profitable in all 3 periods, then failed when I split the data into 6 | `cmd/pairs` |
| Switching between breakout and rotation | Didn't hold up on unseen data | `cmd/regime` |
| Funding carry: buy spot, short the future | Steady in-sample, almost no trades in the last 180 days | `cmd/carry` |

Pairs trading is a good warning: "profitable in every period" can depend on how you split the data.

Numbers and the smaller experiments are in [docs/experiments.md](docs/experiments.md).

## What's in the repo

- `cmd/bot` places orders with the breakout strategy
- `cmd/rotationbot` and `cmd/carrybot` trade a virtual portfolio on live prices and never send orders
- `cmd/backtest` replays the breakout strategy on past data
- `internal/risk` limits total open risk and daily loss, and blocks new trades after a large drawdown
- `internal/exchange/binance` talks to the Binance REST and WebSocket APIs

Prices, sizes and profit use decimals, not floats. The bot asks the exchange for the current position before it places a stop, so it doesn't rely on old state after a restart.

## Run it

```bash
cp .env.example .env       # add your Binance testnet keys
go run ./cmd/bot

go run ./cmd/rotationbot   # no keys needed
go run ./cmd/carrybot      # no keys needed
```

Backtests use public market data and need no keys:

```bash
go run ./cmd/backtest -days 180 -mode full
go run ./cmd/tune -folds 3
go run ./cmd/rotation
go run ./cmd/carry
```

All settings are environment variables, described in [.env.example](.env.example). Telegram alerts and Prometheus metrics are optional.

## Tests

```bash
go test ./...
```
