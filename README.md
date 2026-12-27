# Goldgard

A Uniswap v4 hook that protects liquid-staking LP yield. Built for the UHI9 Hookathon.

Goldgard wraps a protection layer around LP activity. Liquidity providers deposit,
traders keep trading, and the pool quietly becomes more defensive as price risk builds.

**How it works.** On every swap the hook compares pool price against a reference from
`OracleAdapter`, which prefers a fresh Chainlink feed and falls back to recent pool
activity when Chainlink is stale. A healthy market pays the normal fee curve. As
deviation widens, fees rise dynamically. If deviation gets too large, a circuit breaker
pauses the pool before the drift turns into a loss event. A 0.02% insurance premium
funds an ERC-4626 safety module that pays out impermanent loss.

**Why it is cross-chain.** The hook has its own local triggers, but
`GoldgardReactiveWatcher` on Lasna listens to `OraclePriceUpdated` events emitted on
Sepolia and reacts earlier. When divergence between TWAP and Chainlink crosses the
early-warning threshold, it sends a callback through `GoldgardCallbackReceiver`, which
validates the callback path and raises an alert level on the hook. That pre-warms the
defensive fee logic before the next swap is priced, so the pool leans defensive before
the hook would independently have tripped.

## Read the detail

- [Full write-up](goldgard-hookathon/README.md), including sequence diagrams for the
  cross-chain alert flow and the trust boundary at the callback receiver.
- [Backtest report](goldgard-hookathon/BACKTEST_REPORT.md): premium accrual against
  impermanent-loss payout, run over historical Uniswap V3 mainnet swap data as a proxy
  for vETH/USDC and stETH/ETH. The report states what the model does not cover.

## Contracts

| Contract | Role |
| --- | --- |
| `GoldgardHook` | The v4 hook: dynamic fees, circuit breaker, post-swap delta rebalancing |
| `OracleAdapter` | Chainlink reference price with a pool-activity fallback when the feed is stale |
| `GoldgardReactiveWatcher` | Watches Sepolia telemetry from Lasna and applies the early-warning policy |
| `GoldgardCallbackReceiver` | Validates the cross-chain callback path before touching the hook |
| `SafetyModule` | ERC-4626 vault holding premiums and paying impermanent-loss claims |
| `HedgeReserve` | Reserve backing the payout path |
| `RewardDistributor` | Distribution of accrued rewards |

Source in [`goldgard-hookathon/contracts/src`](goldgard-hookathon/contracts/src),
tested with Foundry. Frontend dashboard in
[`goldgard-hookathon/frontend`](goldgard-hookathon/frontend).

## Status

Hackathon build, deployed to Sepolia and Lasna testnets. The contracts are unaudited
and are not intended for production use or real funds.
