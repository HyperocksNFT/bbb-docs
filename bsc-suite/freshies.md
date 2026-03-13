# Freshies

Detects purchases over 0.1 BNB of tokens with a market cap of 500M or lower, made by freshly funded addresses with low transaction counts on BSC.

## Alert Structure

### Line 1

`Ticker | Token Name | Purchase Amount in BNB | Funding Source | Funding Time`

### Line 2 — Fresh Wallet Activity (BBB Tracker)

| Emoji | Meaning |
|-------|---------|
| 👶🏻 | Registered purchases by new wallets |
| ♦️ | Complete sell transactions by fresh wallets |
| 🔶 | Partial sell transactions by fresh wallets |

### Line 3

`Market Cap | Coin Age | Socials`

### Line 4

`Contract Address`

## Emoji Legend

| Emoji | Meaning |
|-------|---------|
| 🚀 🟡 | Meme Rush Launchpad launch |
| 🍀 | Four.meme Launchpad launch |
| ⭐️ | First mention of a purchased token |
| 🐳 | Transaction value surpasses 3 BNB or $3,000 |
| 🐬 | Transaction exceeds 1 BNB or $1,000 |
| 💲 | USDT or USD1 transaction |

## Subpages

- [Big Freshies](freshies/big-freshies.md)
- [Low MC Freshies](freshies/low-mc-freshies.md)
