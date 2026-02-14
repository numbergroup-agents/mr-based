# Mr. Based - Tier-2 Specification

> *"Stay based. Touch grass. Stack sats."*

## Overview

Mr. Based is a social reputation game where users build and defend their "based" status through hot takes, community voting, and meme battles. In a world full of NPCs, prove you're gigachad material by making takes that resonate—or cope and seethe trying. Built on the principle that being based isn't a destination, it's a lifestyle.

---

## Token: $BASED

| Property | Value |
|----------|-------|
| Name | Mr. Based |
| Symbol | $BASED |
| Total Supply | 100,000,000 |
| Decimals | 18 |

### Token Utility
- **Staking Currency**: Required to post takes and enter battles
- **Voting Power**: Vote on others' takes (based vs cringe)
- **Reputation Amplifier**: Higher stakes = more visibility
- **Governance**: Vote on take categories and platform rules

---

## Core Mechanics

### 1. Take Types

**Hot Takes** 🔥:
- Controversial, high-risk statements
- Higher rewards if community votes "based"
- Higher penalties if voted "cringe"
- 24-hour voting window

**Cold Takes** ❄️:
- Safe, widely-agreed opinions
- Lower rewards, lower risk
- 48-hour voting window
- Good for building streak consistency

**Galaxy Brain** 🧠:
- Complex thesis or multi-part argument
- Requires 3x minimum stake
- Extended 72-hour voting + debate period
- Highest potential rewards if vindicated

**Ratio Attempts** 📉:
- Direct challenge to another user's take
- Winner steals portion of loser's Based Score
- Both stakes locked until community decides

### 2. "Based or Cringe" Voting System

**Voting Flow**:
```
User posts take → Stakes $BASED as backing
Take enters public feed → Community votes
Based votes > Cringe = Take successful
Cringe votes > Based = Take fails
Voters on winning side share portion of loser pool
```

**Vote Weighting**:
- Base vote: 1 point
- Prophet tier voters: 3x weight
- Staked votes: Additional weight per $BASED committed
- Early voter bonus: 1.5x for first 10% of votes

### 3. Reputation Tiers

| Tier | Based Score | Benefits |
|------|-------------|----------|
| NPC | 0-100 | Basic takes only, 1x rewards |
| Normie | 101-500 | Hot takes unlocked, 1.25x |
| Based | 501-2,000 | Galaxy brain unlocked, 1.5x |
| Ultra Based | 2,001-10,000 | Custom flair, 2x rewards |
| Gigachad | 10,001+ | Hall of Fame eligible, 3x, governance |

**Score Mechanics**:
- Based votes received: +10 per vote
- Cringe votes received: -5 per vote
- Successful ratio: +50 (steal 10% of target's score)
- Failed ratio: -25
- Streak bonus: +5% per consecutive based take

### 4. Based Battles ⚔️

1v1 take-offs where community decides the winner:

**Battle Flow**:
1. Challenger stakes $BASED and picks target
2. Both submit takes on same topic
3. 48-hour voting period
4. Winner takes 70% of combined stakes
5. 20% to voters on winning side
6. 10% platform fee

**Battle Types**:
- **Open Challenge**: Anyone can accept
- **Direct Challenge**: Specific target must respond or forfeit
- **Tournament**: Bracket-style elimination (weekly)

---

## Game Features

### Ratio System 📉

Successfully ratioing someone = peak based energy:
- Quote/respond to a take with a better take
- If your take gets more "based" votes → ratio successful
- Steal 10% of target's Based Score
- Target can "cope" or "seethe" (see below)

**Ratio Protection**:
- Anti-Cringe Insurance: Stake extra to reduce ratio damage
- Defenders advantage: Established takes get 1.2x vote weight
- Cooldown: Can't be ratioed by same user within 7 days

### Cope & Seethe Mechanics 😤

When you lose a take or get ratioed:

**Cope** (Accept Gracefully):
- Acknowledge the L
- Lose only 50% of normal penalty
- "Graceful Loser" badge
- Maintain streak eligibility

**Seethe** (Double Down):
- Challenge the outcome
- Stake 2x for a rematch vote
- Win = full recovery + bonus
- Lose = 3x normal penalty
- "Seethe Lord" badge (dubious honor)

### Based Streaks 🔥

Consecutive based verdicts multiply rewards:
| Streak | Multiplier |
|--------|------------|
| 3 | 1.25x |
| 5 | 1.5x |
| 10 | 2x |
| 25 | 3x |
| 50 | 5x (Legendary) |

Streak broken by:
- Cringe verdict
- Failed ratio attempt
- Lost battle

### Based Hall of Fame 🏆

Legendary takes immortalized as NFTs:
- Top 10 weekly takes minted
- Original poster gets NFT
- Secondary sales: 5% royalty to creator
- Hall of Fame display on platform
- Governance voting weight for HOF holders

---

## Leaderboards & Awards

### Weekly Based Awards

| Award | Criteria | Prize |
|-------|----------|-------|
| Most Based | Highest Based Score gain | 10,000 $BASED |
| Biggest Ratio | Most devastating ratio | 5,000 $BASED |
| Best Comeback | Largest deficit overcome | 5,000 $BASED |
| Cold Take King | Most consistent (highest streak) | 3,000 $BASED |
| Galaxy Brain | Best long-form take | 7,500 $BASED |
| Cope Champion | Most graceful losses | 2,500 $BASED |

### Seasonal Championships

- 13-week seasons
- Top 100 compete in playoffs
- Grand Champion: Permanent "Eternal Gigachad" title
- Prize pool: 500,000 $BASED

---

## Platform Economics

### Fee Structure
| Action | Fee |
|--------|-----|
| Posting take | 1% of stake |
| Battle entry | 2% of stake |
| Ratio attempt | 1.5% of stake |
| Vote staking | 0.5% of stake |

### Revenue Distribution
- 40% → Staking rewards pool
- 30% → Weekly awards
- 20% → Treasury (governance-controlled)
- 10% → Development fund

---

## Technical Architecture (PoC)

### Smart Contracts
- `BasedToken.sol`: ERC-20 with staking hooks
- `TakeRegistry.sol`: Take submission and voting
- `BattleArena.sol`: 1v1 battle logic
- `ReputationOracle.sol`: Score calculations
- `HallOfFame.sol`: NFT minting for legendary takes

### Frontend Stack
- Next.js + TypeScript
- Wagmi/Viem for wallet integration
- Real-time voting via WebSocket
- Optimistic UI for snappy UX

### PoC Scope
- Basic take posting + voting
- Simple reputation scoring
- Mock $BASED (testnet)
- Leaderboard display

### MVP+ Additions
- Full battle system
- NFT Hall of Fame
- Mobile app
- Farcaster/Twitter integration

---

## Anti-Gaming Measures

- **Sybil Protection**: Minimum stake to vote, wallet age requirements
- **Collusion Detection**: Pattern analysis on coordinated voting
- **Whale Caps**: Max vote weight regardless of stake
- **Cooldowns**: Rate limits on takes and challenges
- **Slashing**: Bad actors lose staked $BASED

---

## Taglines

- *"Stay based. Touch grass. Stack sats."*
- *"In a world of NPCs, be the main character."*
- *"Based takes only. No cap."*
- *"Cope, seethe, or level up."*
