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

### 2. Betting (prediction markets)

- Yes/No markets on anything:
  - "Brune cries before midnight"
  - "Fridge in bed before 1am"
  - "Who wins beer pong"
- Anyone can create a market and the admin resolves it
- **Bets move stocks too.** If everyone backs you to win and you lose, your price tanks. That's where the drama comes from.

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
- **Bets:** open markets you can back
- **TV mode:** live ticker and leaderboard on the house TV. This makes it feel real.
- **Admin panel:** log event results, push news, resolve bets

## How we'd build it

- **Real iPhone app** installed via TestFlight (proposed stack: Expo + Supabase, see `CLAUDE.md`). A web version can come out of the same code for anyone on Android.
- **Login:** pick your name plus a 4-digit PIN. No accounts.
- **Live backend: Supabase (free tier).** Prices need to update on everyone's phone instantly. Don't use GitHub-sync like the World Cup sweep: 15 people trading at once would clash.
- **Push notifications:** "$BRUNE down 20%", "New bet open", "Margin call". This is the main reason to go native.
- **Build effort:** an MVP is a few sessions with Claude, then a test run with 2 or 3 mates

## MVP vs phase 2

| MVP | Phase 2 |
|-----|---------|
| Stocks and trading | Breaking news |
| Event results | Short selling |
| Yes/No bets | Margin calls |
| Portfolio + leaderboard | ASIC investigations |
| TV mode | CMO special, index fund |
| Admin panel | Drinks rules baked into the app |

## Risks to plan for

- **Fake money only.** Real money turns it into actual gambling and causes drama. Settle prizes separately if you want stakes.
- **Admin load:** someone sober-ish has to log results. Keep it to 2 taps per event.
- **Drunk UX:** big buttons, no fiddly inputs, and an undo on trades
- **House wifi or reception:** check it, because the app is dead without it
- **Don't over-build.** Ship the MVP first and only add phase 2 if there's time.

## Inputs needed

- [ ] Dates of the weekend (how long we have)
- [x] The 15 names (see The listings)
- [ ] Planned activities (golf, poker, beer pong etc.)
- [ ] Who's the admin
- [ ] Does Brune know about the app, or is it a surprise?
