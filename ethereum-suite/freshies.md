# Freshies

Alerts for purchases over 0.06 ETH of tokens with a market cap of 500M or lower, made by freshly funded addresses with low transaction counts.

## Alert Structure

### Line 1: Token and Freshies Details

`Ticker | Token Name | Purchase Amount in ETH | Funding Source | Funding Time`

### Line 2: BBB Tracker

| Emoji | Meaning |
|-------|---------|
| 👶🏻 | The number of registered purchases made by fresh wallets |
| ♦️ | The number of registered full sells made by fresh wallets |
| 🔶 | The number of registered partial sells made by fresh wallets |
| ⏳ | The number of registered purchases made by dormant wallets |

### Line 3: Token Information

`Market Cap | Coin Age`

### Line 4: Contract Information

`Contract Address`

### Line 5: Socials and Other Links

## Emoji Reference

| Emoji | Meaning |
|-------|---------|
| ⭐️ | Purchased Token is Mentioned for the First Time |
| 🦄 | Uniswap v3 Liquidity Pool |
| 4️⃣ | Uniswap v4 Liquidity Pool |
| 🐳 | Transaction Value Exceeds 1 ETH |
| 🐬 | Transaction Value Exceeds 0.5 ETH |
| 🍌 | Transactions were Sent via the BananaGun Router |
| Ⓜ️ | Transactions were Sent via the Maestro Router |

## Subpages

- [Big Freshies](freshies/big-freshies.md) — purchases exceeding 0.5 ETH
- [Low MC Freshies](freshies/low-mc-freshies.md) — tokens with MC ≤500K
