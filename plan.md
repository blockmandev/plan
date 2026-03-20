# HedgeLiquid Business Plan - Complete Reference

## 1. Deposit & Activation

| Rule | Value |
|------|-------|
| Minimum Deposit | $30 USDT |
| Supported Chains | BSC (active), ETH (coming soon) |
| Token | USDT (BEP-20 / ERC-20) |
| Deposit Wallets | 5 rotating wallets (auto-rotation) |

**Activation Flow:**
1. User deposits USDT → credited to `balance`
2. User sets sponsor (referral link `?ref=username`)
3. User activates → `balance` converts to `total_invested`
4. ROI starts **24 hours after activation**

---

## 2. Investment Packages & ROI Rates

| Package | Min | Max | Daily ROI | Qualified Directs Required | Levels Open |
|---------|-----|-----|-----------|---------------------------|-------------|
| ID | $30 | $99 | 1.2% | 0 | 0 |
| $100 | $100 | $499 | 1.2% | 0 | 0 |
| $500 | $500 | $1,499 | 1.6% | 3 ($100+ each) | 3 |
| $1500 | $1,500 | $3,999 | 2.0% | 6 ($100+ each) | 6 |
| $4000+ | $4,000 | No limit | 2.5% | 9 ($100+ each) | 9 |

**ROI Rules:**
- Daily ROI credited to user balance
- Rate auto-upgrades when package requirements are met
- **No earnings cap** — users earn indefinitely
- ROI depends on Hyperliquid vault performance (not guaranteed)
- Qualified direct = referral with **$100+ investment**

---

## 3. Direct Referral Bonus

| Rule | Value |
|------|-------|
| Bonus | **5%** of referred user's investment amount |
| When | Paid immediately on referral's activation |
| Requirement | Sponsor must be activated |

---

## 4. Level Income (Unilevel - 9 Levels)

**Prerequisite:** User must have **$500+ total investment** to earn ANY level income.

| Level | Commission Rate | Qualified Directs Required |
|-------|----------------|---------------------------|
| L1 | 5% | 3 |
| L2 | 3% | 3 |
| L3 | 2% | 3 |
| L4 | 2% | 6 |
| L5 | 3% | 6 |
| L6 | 4% | 6 |
| L7 | 4% | 9 |
| L8 | 4% | 9 |
| L9 | 4% | 9 |

**Total: 31% across all 9 levels**

**How it works:**
- Commission is a % of downline user's **daily ROI earnings**
- Every 3 qualified directs ($100+) unlocks 3 levels
- 3 directs → L1-L3 | 6 directs → L1-L6 | 9 directs → L1-L9

---

## 5. Withdrawal System

| Rule | Value |
|------|-------|
| Fee | **10%** |
| Minimum Withdrawal | **$22** |
| Max Per Week | **1 withdrawal** |
| Max Per User Per Day | **$500** |
| Processing Time | **96 hours** |
| Large Withdrawal Flag | >= $1,000 |

**Max Withdrawal by Package:**

| Investment Tier | Max Withdrawal Per Cycle |
|----------------|------------------------|
| $30 - $99 | $30 |
| $100 - $499 | $100 |
| $500 - $1,499 | $500 |
| $1,500 - $3,999 | $1,500 |
| $4,000+ | $3,000 |

**Withdrawal Flow:**
1. User requests → balance deducted immediately
2. System validates (balance, limits, hot wallet)
3. USDT sent to user's registered wallet address
4. User receives: `amount - (amount × 10%)`

---

## 6. P2P Transfer System

| Rule | Value |
|------|-------|
| Fee | **0%** (free) |
| Speed | Instant |
| Restriction | Only within MLM tree (upline/downline) |
| Destination | Recipient's **transfer wallet** (not main balance) |

**Transfer Wallet Rules:**
- `transfer_balance` is separate from `balance`
- Can be used for investment/activation
- **Cannot be withdrawn directly**

---

## 7. Binary Tree

| Rule | Value |
|------|-------|
| Structure | Each user has left + right leg |
| Placement | Auto on **weaker side** (less volume) |
| Volume | Accumulates in both legs |
| Flush | No flush — volume carries forward permanently |

**Leg Definitions:**
- **Stronger Leg** = side with higher volume
- **Weaker Leg** = side with lower volume (matching)

---

## 8. Starter Bonus (Salary Bonus) — 8 Tiers

| Tier | Directs | Stronger Leg | Weaker Leg (Matching) | Total Volume (TIB) | Bonus |
|------|---------|-------------|----------------------|-------------------|-------|
| 1 | 3 | $1,500 | $1,500 | $4,000 | **$40** |
| 2 | 4 | $4,000 | $1,500 | $10,000 | **$100** |
| 3 | 5 | $10,000 | $4,000 | $25,000 | **$400** |
| 4 | 6 | $25,000 | $10,000 | $70,000 | **$1,500** |
| 5 | 7 | $70,000 | $25,000 | $200,000 | **$5,000** |
| 6 | 8 | $200,000 | $70,000 | $500,000 | **$20,000** |
| 7 | 9 | $500,000 | $200,000 | $1,500,000 | **$50,000** |

**Reward Claim Rules:**
- Progress stats **reset to 0** after each claim
- User must rebuild stats from scratch for next tier
- Fields reset: `direct_count_since_claim`, `matching_volume_since_claim`, `total_volume_since_claim`, `left_leg_volume_since_claim`, `right_leg_volume_since_claim`

---

## 9. Monthly Bonus System

**Based on binary matching (NOT ROI)**

| Rule | Value |
|------|-------|
| Qualification Check | 1st of each month |
| Bonus Payment | 10th of each month |
| Tier Lock | Permanent — once achieved, locked forever |
| Fall Below Locked Tier | $0 bonus that month |

**How it works:**
1. User achieves a starter bonus tier → tier is **LOCKED**
2. Each month, system checks if user still meets locked tier requirements
3. If yes → cash bonus paid on 10th
4. If no (fell below) → $0 that month
5. Tier lock only goes UP, never down

**Volume Impact:**
- When a downline member exits (reaches 3x ROI cap), their investment is **removed from upline volumes**

---

## 10. Bonanza Rewards

**Bangkok Trip Bonanza:**
- **Requirements:** 13 Direct Referrals + $3,100 total volume
- **Reward:** Bangkok Trip ($300 value)

---

## 11. Blockchain Configuration

| Setting | ETH | BSC |
|---------|-----|-----|
| Confirmations Required | 12 | 15 |
| USDT Contract | `0xdAC17F958D2ee523a2206206994597C13D831ec7` | `0x55d398326f99059fF775485246999027B3197955` |
| USDT Decimals | 6 | 18 |

---

## 12. Transaction Types

| Type | Description |
|------|-------------|
| `deposit` | User deposit |
| `withdrawal` | User withdrawal |
| `roi` | Daily ROI earnings |
| `direct_bonus` | 5% direct referral bonus |
| `level_bonus` | Level income from downline ROI |
| `p2p_in` | Transfer received |
| `p2p_out` | Transfer sent |
| `reward` | Starter bonus / rewards |

---

## 13. Account Status

| Status | Meaning |
|--------|---------|
| `pending` | Initial — not yet activated |
| `active` | After activation |
| `inactive` | Dormant account |
| `suspended` | Admin suspended |

**Flags:**
- `is_activated` — whether user has activated (invested)
- `is_flagged` — admin flagged (blocks withdrawals)
- `is_admin` — admin privileges

---

## 14. Key Rules Summary

| # | Rule |
|---|------|
| 1 | ROI is NOT guaranteed — depends on vault performance |
| 2 | No earnings cap — unlimited earning potential |
| 3 | 24-hour delay before ROI starts after activation |
| 4 | Monthly bonus tiers are permanently locked once achieved |
| 5 | Binary volume never flushes — carries forward |
| 6 | Qualified directs = $100+ investment only |
| 7 | Binary placement is automatic on weaker leg |
| 8 | When users exit at 3x ROI, investment removed from upline volumes |
| 9 | Transfer wallet can invest but cannot withdraw |
| 10 | Sponsor/referrer required for activation |
| 11 | Only earnings can be withdrawn — deposits are for investment only |
| 12 | Withdrawals go to user's registered wallet address only |
