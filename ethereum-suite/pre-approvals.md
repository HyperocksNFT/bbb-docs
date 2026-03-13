# Pre-Approvals

Alerts for tokens approved by at least 7 different wallets before trading opens.

## Alert Structure

### Line 1

`Token Name | Ticker`

### Line 2

`Contract Address`

### Line 3

`Deployer Address and Wallet Funding Status`

### Line 4

`Tax Rates and Purchase Restrictions`

### Line 5 — Wallet Analysis

- Combined holdings across all approving addresses
- Percentage of interconnected wallets among approvers
- Percentage of newly created wallets in the approval set

## Indicator Meanings

| Emoji | Meaning |
|-------|---------|
| 🟢 | Pre-approving wallet that doesn't meet criteria for freshness |
| 🔴 | Pre-approving wallet meeting the fresh wallet criteria |
