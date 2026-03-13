# Difference Checker

Alerts for newly verified contracts with similar code structure to previously deployed contracts.

## Alert Structure

### Line 1: Token Details

`Token Name | Ticker | Checksum Analysis Results`

### Line 2: Contract Information

`Contract Address`

### Line 3: Socials and Other Links

Social media and relevant external links.

### Line 4: Contract Analysis Results

`Number of Altered Code Lines | Related Token Name | All-Time High Market Cap | Rug Check Outcome`

## Emoji Legend

| Emoji | Meaning |
|-------|---------|
| ⬛️ | A token that became a rug |
| 🟩 | Count of legitimate tokens sharing similar checksum findings |
| 🟥 | Count of rugged tokens with matching checksum analysis |
| ↪️1️⃣ | Contract deployed by identical deployer address |
| ↪️2️⃣ | Contract deployed by connected address to original deployer |
| 💤 | Contract not yet launched |
