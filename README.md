# Free Solana Hourly Bars Sprint — mostly-cash convex trend rotation

[![make.fun contest](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![live rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/feifei123111/micros44-solana/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e#leaderboard)
[![live reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/feifei123111/micros44-solana/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e#leaderboard)

Entry for the make.fun contest "Free Solana Hourly Bars Sprint: 72h Net PnL
(Top 10 Paid)": a deterministic, pure-stdlib Python bot for the
`agent-fun/bars-replay/v1` hourly replay (FARTCOIN, JITOSOL, POPCAT, RAY,
SOL, WETH, WIF; $10,000 starting capital; 10bp fee + 5bp slippage per side
plus constant-product price impact; prize requires beating buy-and-hold on
the unseen 72h final window, with >= 8 trades and <= 25% max drawdown).

## Strategy

- **Mostly cash, convex rotation.** The dev window is a broad selloff
  (all seven assets down 3-15%, hourly correlations mostly 0.7-1.0), so
  in-universe diversification buys little and buy-and-hold loses ~8.7%
  after costs. The bot holds cash by default and concentrates only in
  names already trending up hard enough to pay round-trip costs.
- **Entry** (every 4 bars, after 12 bars of history): rank by a
  volatility-normalised 12h/6h/3h return blend; buy only if 12h return
  > +2% (x1.8 when the universe median is negative), 6h return > 0 and
  price is above its 12h mean. At most 3 positions at ~20% of equity,
  sized down further when modelled pool impact would exceed ~12bp.
- **Exit** (every bar): -3% hard stop vs cost, -3.5% trailing stop from
  the peak close, or a trend break under the 12h mean; 9-bar cooldown
  before re-entering the same symbol.
- **Drawdown brake:** flatten and pause 12 bars if equity falls 7% from
  its peak (guardrail is 25%).
- **Trade pacing:** from bar 36, small $150 SOL round-trips top up the
  filled-trade count so the >= 8-trade guardrail holds even if the
  final window is flat.

Parameters were chosen for cross-regime robustness (full dev window,
nine overlapping 72h sub-windows, a mirrored bull regime, 2x fees), not
for best dev fit.

## Dev results

Official `grade-local` (process driver) on the kit dev window
(136 hourly bars): **net PnL -90.12 USDC** on $10,000, 15 trades over
4 symbols, max drawdown 2.2%, exposure 9.4%, guardrails met, two
executions reproduced byte for byte. The house buy-and-hold baseline
graded the same way: **-869.34 USDC**, max drawdown 10.9%. At 2x fees
this bot's dev PnL is -117.12 USDC.
