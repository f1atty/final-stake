# Brune's Final Stake: Bucks Trading App

Concept doc for a weekend-long trading/betting game for Brune's bucks party. Brune spent 7 years at Stake, ending up as CMO, so the app is built around Stake vibes.

- **Format:** 2-night house stay, 15 boys
- **Status:** Working draft, not final. Everything here is up for debate (Brad to add his input). Waiting on inputs (see bottom).

## The concept

**Name: "Brune's Final Stake"**. A nod to his 7 years at Stake, and his last weekend as a single man. Uses the word, not their brand (no logos, colours or UI copied 1:1).

- Each of the 15 boys is a listed stock with a ticker ($BRUNE, $FRDGE etc.)
- Everyone starts with $10,000 of fake cash and trades all weekend on their phone
- Prices move on **fundamentals** (winning events) and **sentiment** (what the boys buy and sell)
- Highest net worth on Sunday morning wins "Wolf of the Weekend"

## The listings

15 boys, 15 stocks. Tickers are drafts (max 5 letters) and can change.

| # | Name | Ticker | Notes |
|---|------|--------|-------|
| 1 | Brune | $BRUNE | The groom. Blue chip, extra-large swings |
| 2 | Braas | $BRAAS | |
| 3 | Flatty | $FLAT | |
| 4 | Jabes | $JABES | |
| 5 | Uzzi | $UZZI | |
| 6 | Fridge | $FRDGE | |
| 7 | Karoo | $KAROO | |
| 8 | Pon | $PON | |
| 9 | Cheese | $CHZ | |
| 10 | Joess | $JOESS | |
| 11 | Fiddy | $FIDDY | |
| 12 | Sherm | $SHERM | |
| 13 | P. Willy | $PWILY | |
| 14 | Simon | $SIMON | |
| 15 | Larish | $LARSH | |

## Core mechanics

### 1. Stock prices

- Everyone IPOs at $10
- **Event results:** win +15%, podium +5%, last place -10%. The admin logs results.
- **Trading pressure:** every buy pushes the price up a bit and every sell pushes it down. That makes pumping your mate (or yourself) a real strategy.
- **$BRUNE is the blue chip:** extra-large swings, plus a "BRUNE 15" index fund for the cowards

### 2. Betting markets (Polymarket style, anything goes)

Brune loves a punt, so this is a core feature, not a side bit.

**Creating markets**
- Anyone can create a market on anything: bets, dares, predictions. No approval.
  - "Brune cries before midnight"
  - "Fridge skulls a VB in under 5 seconds"
  - "Who spews first?" (multi-outcome, one option per boy)
- Each market has a question, outcomes (Yes/No or multiple choice), a close time and a "resolves by" rule
- **The creator seeds the pot from their own cash** (e.g. $200 minimum). That's the filter: shit markets just sit there, and the creator wears the cost.
- The creator earns a small cut of the volume (e.g. 2%), so good markets pay off

**Trading**
- Outcomes trade like shares between $0 and $1, and the price is the crowd's odds (Yes at $0.70 = 70% chance)
- A winning share pays $1 and a losing one pays $0
- You can sell before the market closes to lock in profit or cut losses
- Prices are set by an automated market maker (LMSR or CPMM), so there's always someone to trade against. No order book.

**Resolving (no admin)**
1. When the market closes, the creator proposes the result
2. A **15 minute dispute window** opens and everyone gets a push notification
3. No dispute: the market settles automatically
4. Disputed: a **crowd vote** decides. Majority wins, and the voters are everyone except the boys the market is about.
5. If a vote is a tie or nobody votes, the market is void and everyone gets their money back
- Lying about a result and getting overturned costs the creator a fine (and a drink)

**Chaos rules**
- **Betting on yourself is allowed.** Throwing your own dare is part of the game.
- **Markets move stocks.** If a market is about a boy, the result nudges his stock (e.g. a big Yes win +5%, a public failure -5%)
- **Trending feed:** the hottest markets by volume go at the top, and they show on the TV

### 2a. The Pokies

- A slot machine mini-game using the boys' faces as symbols
- Spend fake cash to spin. Three Brunes is the jackpot.
- Progressive jackpot that grows with every spin across the group and shows live on the TV
- Optional house rules: hitting the jackpot means you hand out drinks; a losing streak means you take one

### 3. Chaos layer (the fun bit)

- **Breaking news:** the admin pushes random headlines like "$SHERM caught texting ex, -20%" or "$KAROO buys round, +10%"
- **Short selling:** bet against your mates
- **Margin calls:** drop below $1,000 and you drink and get a bailout
- **ASIC investigation:** random insider trading "audits" and fines
- **Trading halt overnight** while everyone sleeps, then the opening bell on Saturday morning
- **CMO special:** Brune gets one "marketing campaign" per day to pump any stock 25%

### 4. Drinks integration

- Lose a bet, take a sip proportional to the loss
- Your stock hits a new low, you drink
- Dividends get paid in drinks you hand out

## Screens

- **Portfolio:** cash, holdings, P&L (styled like Stake)
- **Market:** all 15 stocks with sparkline charts
- **Bets:** trending and new markets, create a market, your open positions, disputes to vote on
- **Pokies:** the slot machine
- **TV mode:** live ticker, leaderboard, hottest markets and jackpot on the house TV. This makes it feel real.
- **Admin panel:** log event results and push news (betting markets don't need an admin)

## How we'd build it

- **iPhone and Android:** either a real app or a web app, see `OPTIONS.md`. Same Supabase backend either way.
- **Login:** pre-made accounts, one per boy (see Accounts below)
- **Live backend: Supabase (free tier).** Prices need to update on everyone's phone instantly. Don't use GitHub-sync like the World Cup sweep: 15 people trading at once would clash.
- **Push notifications:** "$BRUNE down 20%", "New bet open", "Margin call". This is the main reason to go native.
- **Build effort:** an MVP is a few sessions with Claude, then a test run with 2 or 3 mates

## Accounts

Every boy has a real account, so every trade, bet, market and vote is tied to who did it.

**Pre-made, not sign-up**
- We create all 15 accounts up front (a setup script seeds them into Supabase Auth)
- Username = nickname (e.g. `fridge`). Password = a generated 6-character code (Supabase needs at least 6).
- Behind the scenes each account uses a fake email (e.g. `fridge@finalstake.app`). The boys never see it or get emails.
- **Option: personal login links.** Each boy gets a one-tap link that logs him straight in, with no typing. Better for drunk thumbs, slightly more to build.

**Sharing logins**
- DM each boy his own login. **Don't post them in the group chat**, or anyone can trade as anyone.
- The app stays logged in on the phone, so they only enter it once
- They can change their password in the app, and an admin can reset a forgotten one

**Who did what**
- Every action is stored with the player and a timestamp: trades, bets, markets created, results proposed, disputes, votes, pokies spins
- The server checks you can only act as yourself (Supabase row-level security)
- A **public activity feed** shows it to everyone: "Sherm bought 50 $BRUNE", "Karoo created 'Fridge spews before 11pm'". Half the fun is seeing who's betting against who.
- An admin flag on accounts (for event results and news only)

## MVP vs phase 2

| MVP | Phase 2 |
|-----|---------|
| Stocks and trading | Breaking news |
| Event results | Short selling |
| Betting markets: create, trade, resolve, dispute (Yes/No) | Margin calls |
| Portfolio + leaderboard | ASIC investigations |
| TV mode | CMO special, index fund |
| Admin panel (events and news) | Drinks rules baked into the app |
| The Pokies | Multi-outcome markets, creator fees, markets moving stocks |

## Risks to plan for

- **Fake money only.** Real money turns it into actual gambling and causes drama. Settle prizes separately if you want stakes.
- **Admin load:** someone sober-ish has to log event results. Keep it to 2 taps per event. Betting markets resolve themselves.
- **Market spam:** with no approval, the creator's seed money is the only filter. If it gets out of hand, raise the minimum seed.
- **Dispute fatigue:** if every market gets disputed, the boys will stop voting. A fine for losing a dispute discourages trolling.
- **Economy balance:** betting markets and the Pokies can create or destroy a lot of cash. Run the simulator to check that one lucky spin doesn't decide the whole weekend.
- **Drunk UX:** big buttons, no fiddly inputs, and an undo on trades
- **House wifi or reception:** check it, because the app is dead without it
- **Don't over-build.** Ship the MVP first and only add phase 2 if there's time.

## Inputs needed

- [ ] Dates of the weekend (how long we have)
- [x] The 15 names (see The listings)
- [ ] Planned activities (golf, poker, beer pong etc.)
- [ ] Who's the admin
- [ ] Does Brune know about the app, or is it a surprise?
