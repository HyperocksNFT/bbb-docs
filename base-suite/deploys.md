# Deploys

Alerts for tokens launched via Clanker or Zora launchpads on Base.

## Alert Structure

### Line 1: Deploy Details

Safety indicators and alert category.

### Line 2: Token Details

`Ticker | Token Name`

### Line 3: Contract Information

`Contract Address`

### Lines 4.1–4.6: Social & Twitter Metrics

- Twitter handle and follower count
- Username history (if recycled)
- Notable followers
- Ethos score
- Farcaster details

### Line 5

Links to Sigma, Banana, Maestro, Maestro PRO, and Based.

## Safety Indicator System

| Indicator | Meaning |
|-----------|---------|
| 🟥 | Deployer has 3–4 previous deploys |
| 🟩 | Twitter or Farcaster profile linked to the token |
| 🟩 🟩 🟩 | Linked Twitter has notable followers + 1–2 prior deploys + ethos score ≥1000 |
| ⭐️ | Clean deployment history |
