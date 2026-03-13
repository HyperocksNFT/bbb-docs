# Solana Suite

A comprehensive monitoring and alerting system for Solana blockchain activities, comprising 60+ distinct alert types organized into functional groups.

## Alert Categories

### Freshie-Based Alerts

Monitoring newly funded addresses with low transaction histories:

- **Freshies** — standard freshies (>0.47 SOL purchases)
- **TG Freshies** — bot router purchases by fresh wallets
- **Old Freshies** — freshies with 24+ hour funding age

### Dormant Wallet Alerts

Tracking activity from previously inactive addresses:

- **Dormants** — >3 SOL purchases by long-inactive wallets
- **Semi-Dormants** — low MC tokens, >1 SOL purchases

### Protocol-Specific Monitors

- Vanish protocol buys and sells
- SNS-designated address purchases
- Bundle transactions and exits

### Pattern Recognition

Behavioral analysis including:

- Price volatility (50%+ drops)
- Volume spikes
- Inflow events across fresh/dormant wallet categories

### Launch Platform Tracking

- **Migrations Tracker** — bonding curve completions
- **Deploy alerts** for Pump.fun, Moonshot, Boop.fun, BelieveApp
- Platform-specific filters (follower counts, first-time deployers)

### Market Mechanics

- Jupiter DCA orders (>15 SOL buys, >1% supply sells)
- Liquidity inflows monitoring
- Bags claims tracking

## Subpages

- [Freshies Sells](freshies-sells.md)
- [Migrations Tracker](migrations-tracker.md)
