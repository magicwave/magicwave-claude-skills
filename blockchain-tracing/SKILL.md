---
name: blockchain-tracing
description: Use when reconstructing missing cryptocurrency cost basis from on-chain evidence, resolving tax-tool "Reconciliation Event" or "$0 basis" entries, tracing wallet provenance across HD-derived addresses and multiple EVM chains, auditing ETH/BTC flows for tax reporting, verifying FIFO tax-lot chains against blockchain records, or correcting phantom short-term gains from untraced transfers
---

# Blockchain Tracing for Cost-Basis Forensics

## Overview

Reconstruct missing crypto cost basis by correlating exchange exports, wallet files, and on-chain records. Most "lost basis" problems are solvable because the evidence exists — it just lives in three separate silos (exchange CSV, wallet export, blockchain explorer) that the user's tax tool couldn't stitch together.

**Core principle:** Never estimate. Document cold trails as UNRESOLVED with their fallback basis. Defensibility against audit matters more than completeness.

## When to Use

- CoinLedger/CoinTracker/Koinly show "Reconciliation Event" or zero-basis disposals
- User has phantom short-term gains on assets they actually held long-term
- Tax prep needs FIFO lot provenance verified on-chain
- Multi-wallet, multi-chain trace (the user has 4+ addresses, possibly same seed)
- Pre-2018 ShapeShift / Changelly swaps where the exchange record is dead
- DeFi ETH↔token cycles created untracked new lots

## Investigative Workflow

1. **Inventory** — read ALL exports in `resources/` before touching any API. Exchanges, wallets, tax tools, notes. Most answers are already there.
2. **Identity map** — group addresses by owner. HD derivation, shared seeds, same-address-across-chains, exchange deposit addresses.
3. **Acquisition sources** — where did each asset enter user control? Purchase / swap / mining / airdrop.
4. **Trace forward** — every hop until current holding or disposal. Internal txs, bridges, DEX swaps create new lots.
5. **FIFO match** — each disposal against oldest-available lot. Track term (>12 months = long).
6. **Deliverable** — audit markdown + multi-sheet xlsx flow trace. Evidence chain per finding.

## Etherscan V2 API (the only option in 2024+)

Base URL: `https://api.etherscan.io/v2/api` — **V1 is dead.** Any code hitting `api.etherscan.io/api` (no `/v2/`) fails with a migration error.

**`chainid` is required** (V1 used subdomains, V2 unified them):

| chainid | Chain |
|---------|-------|
| 1 | Ethereum mainnet |
| 42161 | Arbitrum One |
| 10 | Optimism |
| 137 | Polygon |
| 8453 | Base |
| 56 | BSC (PAID PLAN ONLY — free tier blocked) |

**Free tier:** 5 calls/sec → `sleep 0.22` between calls. For BSC on free tier, WebFetch `bscscan.com` HTML pages instead.

**Core endpoints** (all take `&address=0x...&apikey=...`):

```
# External (EOA-initiated) transfers
&module=account&action=txlist&startblock=0&endblock=99999999&sort=asc

# Internal transfers — REQUIRED for DeFi returns (router→user)
&module=account&action=txlistinternal

# All ERC-20 movements
&module=account&action=tokentx

# Single token
&module=account&action=tokentx&contractaddress=0x...

# Balance
&module=account&action=balance&tag=latest
```

**CRITICAL:** `txlist` does NOT include internal transactions. If the user received ETH from a Uniswap router (token→ETH swap return), it arrives via internal tx and is invisible in `txlist`. Always query both for DeFi-active addresses.

**Response pattern:**
```python
d = json.load(response)
if d['status'] == '1':
    for tx in d['result']:
        eth = int(tx['value']) / 1e18
elif d.get('result'):
    print(d['result'][:300])  # usually error string
```

## Wallet Identity Mapping

**HD derivation paths** (same seed → different addresses per chain):

| Path | Purpose |
|------|---------|
| `m/44'/0'/0'/0/N` | BTC legacy (1...) |
| `m/49'/0'/0'/0/N` | BTC P2SH (3...) |
| `m/84'/0'/0'/0/N` | BTC bech32 (bc1...) |
| `m/44'/60'/0'/0/N` | ETH standard (MetaMask) |
| `m/44'/60'/N'/0/0` | ETH Ledger Live |

**Jaxx Liberty exports** commonly carry TWO seeds (`firstkeys`/`secondkeys` sheets), each with 20 derived addresses. If MetaMask addresses match the `secondkeys` ETH row, both wallets share a seed → one user identity.

**Cross-chain same-address:** modern users use one 0x... address on 4–6 EVM chains simultaneously. Check every chain for every address. Etherscan's "Multichain Portfolio" view (via WebFetch) shows balances across chains.

**Hidden-seed check:** if a seed was imported to a BTC-only wallet (Electrum), check the first 20 derived ETH addresses for activity — the same seed may have been imported elsewhere.

## Known Addresses (ETH mainnet)

**Binance hot wallets** (verify via Etherscan labels, list rotates):
```
0x28c6c06298d514db089934071355e5743bf21d60  Binance 14
0x21a31ee1afc51d94c2efccaa2092ad1028285549  Binance 7
0xdfd5293d8e347dfe59e90efd55b2956a1343963d  Binance 8
0x3f5ce5fbfe3e9af3971dd833d26ba9b5c936f0be  Binance 1
0xf977814e90da44bfa03b6295a0616a897441acec  Binance 20
0x21d45650db732cE5dF77685d6021d7D5d1da807f  Binance US 5
```

**Coinbase:** uses rotating hot wallets — don't hardcode. Use Etherscan's "Funded By" label or match via the Coinbase export's destination-address column.

**Liquid staking / bridges / DEX:**
```
Lido stETH submit:      0xae7ab96520de3a18e5e111b5eaab095312d7fe84
wstETH:                 0x7f39c581f595b53c5cb19bd0b3f8da6c935e2ca0
RocketPool rETH:        0xae78736cd615f374d3085123a210448e74fc6393
Coinbase cbETH:         0xbe9895146f7af43049ca1c1ae358b0541ea49704
Arbitrum L1 inbox:      0x4dbd4fc535ac27206064b68ffcf827b0a60bab3f (depositEth)
Uniswap V2 Router:      0x7a250d5630b4cf539739df2c5dacb4c659f2488d
Uniswap V3 Router:      0xe592427a0aece92de3edee1f18e0157c05861564
1inch v5 Router:        0x1111111254eeb25477b68fb85ed929f73a960582
USDC: 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48
USDT: 0xdac17f958d2ee523a2206206994597c13d831ec7
DAI:  0x6b175474e89094c44da98b954eedeac495271d0f
```

**Arbitrum L2:** `wstETH 0x5979D7b546E38E414F7E9822514be443A4800529`, `rETH 0xEC70Dcb4A1EFa46b8F2D97C310C9c4790ba5ffA8`

## FIFO Tax Lot Tracking

```python
# Lots persist identity as they move between user addresses
tax_lots = [{
    'lot_id': 'L001', 'date': '2017-05-25', 'addr': 'Acct 2',
    'original_eth': 5.0, 'remaining_eth': 4.0,
    'cost_per_eth': 196.85, 'cost_basis': 984.27, 'source': 'Coinbase',
}]
address_holdings = {'Acct 2': [('L001', 4.0)], ...}
```

**Three operations:**
- `add_lot` — on acquisition (purchase, swap-in, mining receipt at FMV).
- `transfer_fifo(from, to, amt)` — between user's own addresses. **Preserves lot identity** (same date, same basis). Never creates new lot.
- `consume_fifo(addr, amt, date, price)` — external disposal. FIFO oldest-first. Each consumed slice → one gain/loss record. Term = LONG if >12mo.

**DeFi swaps DO create new lots.** ETH→DAI consumes ETH lot; DAI→ETH creates new ETH lot with basis = FMV at receipt; holding period resets.

**Bridges:** treat as disposal to match tax software (CoinLedger treats L1→L2 bridge as disposal). L2 ETH then has basis = FMV at bridging. Consistency with the user's existing tax tool matters more than philosophy.

## Data Source Quirks

| Source | Watch for |
|--------|-----------|
| Coinbase `All-TX_*.xlsx` | Destination address in **Notes** field, not a column. Parse "Sent X ETH to 0x..." |
| Coinbase `RAWTX_*.xlsx` | No destination. Filenames lie about date ranges — check content. |
| CoinLedger audit CSV | "Reconciliation Event" rows = zero-basis phantoms. These are the targets. |
| CoinTracker xlsx | STAKING_REWARD and SPAM type tags. Has tx hashes + explorer URLs. |
| Electrum CSV | `value` signed (+ recv / − sent). Timestamp is **LOCAL timezone**, unlabeled. Fee excluded from value. |
| Jaxx Liberty xlsx | Two sheets (`firstkeys`, `secondkeys`) = two seeds. Each lists 20 derived addrs + paths. |

## Timezones

| Source | TZ |
|--------|-----|
| Etherscan `timeStamp` | Unix epoch UTC |
| Coinbase exports | UTC (`Z` suffix) |
| Electrum CSV | LOCAL system TZ (unlabeled) — common trap |
| CoinLedger | Check header — often "America/Los_Angeles" |

Always normalize to UTC before matching. `datetime.fromtimestamp(ts, tz=datetime.timezone.utc)`.

## Common Gotchas

1. **Internal txs ignored** → missed DeFi ETH returns. Always query `txlistinternal`.
2. **Gas fees** aren't separate tx rows; sum `gasPrice * gasUsed` for exact balance reconciliation.
3. **Airdrop scam tokens** with URL names ("Visit [site] and claim"). Ignore — not real holdings.
4. **One address ≠ one lot.** An address can hold ETH from multiple acquisitions.
5. **DeFi re-acquisition resets term.** Every ETH→token→ETH round trip creates a new lot with a new holding period.
6. **Net vs gross amounts.** Exchange shows gross send; wallet sees net after miner fee. Small deltas are fees, not errors.
7. **Verify balance math** at each step: `Σ inflows − Σ outflows − gas ≈ ending balance`. Discrepancies mean a missed tx.

## Dead Ends — Don't Waste Time

- **ShapeShift txstat API** (`classic.shapeshift.com/txstat/...`) — dead, redirects to SPA. Reconstruct from wallet records instead (match BTC-out timestamp to ETH-in timestamp within a few minutes).
- **Any V1 Etherscan endpoint** — dead.
- **BSC via free Etherscan** — blocked. Use `bscscan.com` HTML via WebFetch.
- **Assuming single-chain activity** for any address — almost always wrong today.

## Deliverables

**Audit markdown (`forensics_audit.md`):** problem statement, wallet identity map, acquisition sources with evidence, disposition map, provenance chain per critical item, unresolved items with fallback basis.

**Flow-trace xlsx (multi-sheet):**
- `Summary` — totals + tax-impact comparison (tool's wrong answer vs corrected)
- `ETH_Flow_Log` — chronological, one row per on-chain event, categorized
- `Tax_Lots` — acquisitions with remaining balance + PARTIAL/FULLY_CONSUMED status
- `Disposal_Analysis` — FIFO matching per disposal → lot → gain/loss + term
- `Address_History` — running balance per address
- `{L2}_Activity` — separate sheet per non-mainnet chain

## Cross-Referencing Pattern

Finding an event in one source → search neighbors in others within minutes:
- Coinbase "Send" 04:55 UTC → wallet "Receive" 04:55 UTC (same tx, different view)
- Electrum BTC send 23:19 UTC → ShapeShift ETH in 23:33 UTC (14 min swap window)

Amount matching tolerates small fee deltas (0.04% typical). BTC-value × spot ≈ ETH-value × spot within ~1.5% (ShapeShift era fees).

## Red Flags

- Claim that a lookup will be fast without reading existing exports first → **stop, inventory `resources/` first**
- Using `txlist` alone for a DeFi-active address → **also query `txlistinternal`**
- Timezone-unlabeled CSV treated as UTC → **check wallet software docs**
- "The user said it was Binance" → **verify on-chain label; check other chains**
- Filling a zero-basis with estimate → **flag as UNRESOLVED with conservative fallback**
