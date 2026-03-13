# Ethereum Suite

The Ethereum Suite provides 18 monitoring tools for tracking wallet activity, token launches, and on-chain patterns on the Ethereum network.

## Tools Overview

| Tool | Description |
|------|-------------|
| [Freshies](freshies.md) | Alerts for purchases over 0.06 ETH of tokens with MC ≤500M by freshly funded addresses |
| [Big Freshies](freshies/big-freshies.md) | Alerts for purchases exceeding 0.5 ETH under similar conditions |
| [Low MC Freshies](freshies/low-mc-freshies.md) | Alerts for purchases over 0.02 ETH of tokens with MC ≤500K |
| [Dormants](dormants.md) | Alerts for purchases over 0.06 ETH by addresses inactive for at least 2 weeks |
| [Low MC Dormants](dormants/low-mc-dormants.md) | Dormant alerts for tokens under 500K market cap |
| [ENS Buys](ens-buys.md) | Alerts for purchases by addresses with a designated ENS domain |
| [Bundles](bundles.md) | Alerts for block 0 or 1 purchases by freshly funded addresses |
| [Snipers Sales](bundles/snipers-sales.md) | Alerts for sales by addresses acquiring tokens in block 0 or 1 |
| [Normie Buys](normie-buys.md) | Alerts for purchases over 0.2 ETH via DEX frontend |
| [Difference Checker](difference-checker.md) | Alerts for newly verified contracts with similar code structure |
| [Unique Contracts](unique-contracts.md) | Alerts for newly deployed contracts with 3 or fewer identical checksums |
| [Pre-Approvals](pre-approvals.md) | Alerts for tokens approved by 7+ different wallets before trading opens |
| [Launches Tracker](launches-tracker.md) | Alerts for token launches matching selected criteria |
| [MEV Launch](launches-tracker/mev-launch.md) | Alerts for launches with direct payment to MEV to deploy |
| [Hidden Deploy](launches-tracker/hidden-deploy.md) | Alerts for launches deliberately hidden from deploy trackers |
| [Old Deploy](launches-tracker/old-deploy.md) | Alerts for launches with deployment more than 2 days before trading opened |
| [Low Max Buy](launches-tracker/low-max-buy.md) | Alerts for launches with buy limits not exceeding 0.5% of token's total supply |
| [High Liquidity](launches-tracker/high-liquidity.md) | Alerts for launches where initially added liquidity exceeds 20 ETH |
