# Pre-Approvals

Alerts for tokens approved by 5 or more different wallets before trading launch on Base.

## Alert Structure

### Line 1 — Token Basics

`Token Name | Ticker`

### Line 2 — Contract Data

`Contract Address`

### Line 3 — Deployer Info

`Deployer Wallet Address | Funding Status`

### Line 4 — Contract Specs

`Tax Rates | Purchase Restrictions (if applicable)`

### Line 5 — Wallet Analysis

- Total balance: The cumulative balance of all approving addresses
- Percentage of interconnected wallets among approvers
- Percentage of newly-created wallets among approvers

## Indicator System

| Emoji | Meaning |
|-------|---------|
| 🟢 | Approving wallet doesn't match fresh wallet characteristics |
| 🔴 | Approving wallet matches fresh wallet criteria |
