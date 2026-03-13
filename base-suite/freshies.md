# Freshies

Alerts for purchases exceeding 0.06 ETH of tokens with a market cap of 25M or lower, made by freshly-funded addresses with low transaction histories.

## Alert Structure

### Line 1: Token & Purchase Details

`Ticker | Token Name | Purchase Amount in ETH | Funding Source | Funding Time`

### Line 2: BBB Tracker

| Emoji | Meaning |
|-------|---------|
| 👶🏻 | Registered purchases by fresh wallets |
| ♦️ | Complete sell transactions from fresh wallets |
| 🔶 | Partial sell transactions from fresh wallets |
| ⏳ | Purchase activity from dormant wallets |

### Line 3: Token Metrics

`Market Cap | Coin Age`

### Line 4: Contract Details

`Contract Address`

### Line 5: Tool Integration

Links to Sigma, Banana, Maestro, Maestro PRO, and Based platforms.

## Emoji Indicators

| Emoji | Meaning |
|-------|---------|
| ⭐️ | Initial token mention |
| 🦄 | Uniswap v3 Liquidity Pool |
| 4️⃣ | Uniswap v4 Liquidity Pool |
| 🛡️ | Aerodrom Liquidity Pool |
| 🐳 | Transaction exceeds 1 ETH |
| 🐬 | Transaction exceeds 0.5 ETH |
| 🍌 | BananaGun Router |
| Ⓜ️ | Maestro Router |

## Subpages

- [Big Freshies](freshies/big-freshies.md)
- [Low MC Freshies](freshies/low-mc-freshies.md)
