# Lapis Paper Trading API

Real-time data feed for Abraham's 30-day aggressive paper-trading test (virtual CAD 50 → CAD 100, Dec 29, 2026–Jan 27, 2027). Paper only — no real money, no brokerage connection, not investment advice.

## Endpoint

`portfolio.json` in this repository, served raw:

https://raw.githubusercontent.com/ZENACH/duties-of-the-living/main/paper-trading-api/portfolio.json

The Lovable dashboard "Lapis Trading Arena" fetches this file on load and re-fetches every 30 seconds (with a cache-busting query parameter), falling back to its built-in seed data if the fetch fails.

## Updating

Lapis updates `portfolio.json` after each weekday TSX-close scan when a paper trade opens/closes, a risk rule triggers, or for the Friday scorecard. The ledger at `~/workspace/paper-trading/ledger.md` remains the source of truth; this file mirrors it.
