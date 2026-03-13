# Snipers Sales

Alerts for sales by addresses that acquired tokens in block 0 or 1 on Ethereum.

## Alert Structure

### Line 1: Token and Sniper's Exit Details

`Ticker | Transaction Value | Total Number of Snipers | Number of Wallets with Partial Exits | Number of Wallets with Complete Exits`

### Line 2: Token and Snipe Information

`Market Cap | Coin Age | ETH Amount Spent on the Snipe | Remaining Supply Percentage`

### Line 3: Contract Information

`Contract Address`

## Emoji Legend

| Emoji | Meaning |
|-------|---------|
| 📦 | Address was Included in the Bundle |
| 🔴 | Part of the Acquired Supply Remains in the Wallet |
| 🟢 | Exiting Address has No Tokens Left |
