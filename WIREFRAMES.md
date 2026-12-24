# Wireframes (very rough)

Low-fi sketches to show roughly how the app could look and flow. Not designs. Everything here is up for debate, same as `CONCEPT.md`.

Numbers, names and markets are made up.

## Navigation

Bottom tab bar on every main screen:

```
[ Home ]  [ Market ]  [ Bets ]  [ Pokies ]  [ Feed ]
```

Flow:

```
Login ─► Home ─┬─► Market ─► Stock detail ─► Buy/Sell sheet
               ├─► Bets ─┬─► Market detail ─► Bet sheet
               │         ├─► Create market
               │         └─► Resolve / Vote
               ├─► Pokies
               └─► Feed

Admins only:  Home ─► (menu) ─► Admin panel
House TV:     separate TV mode screen
```

---

## 1. Login

```
┌──────────────────────────────┐
│                              │
│        BRUNE'S               │
│        FINAL STAKE           │
│        ───────────           │
│     the last trade before    │
│        the big day           │
│                              │
│  Username                    │
│  ┌────────────────────────┐  │
│  │ fridge                 │  │
│  └────────────────────────┘  │
│                              │
│  Password / PIN              │
│  ┌────────────────────────┐  │
│  │ ● ● ● ● ● ●            │  │
│  └────────────────────────┘  │
│                              │
│  ┌────────────────────────┐  │
│  │       LET'S PUNT       │  │
│  └────────────────────────┘  │
│                              │
│  Forgot it? Ask Flatty/Brad  │
└──────────────────────────────┘
```

- Login once, app remembers you
- No sign-up: accounts are pre-made and DM'd

---

## 2. Home (portfolio)

```
┌──────────────────────────────┐
│ $FRDGE (you)        ⚙  🔔 3  │
│                              │
│  Net worth                   │
│  $12,480.20                  │
│  ▲ +$2,480 (+24.8%) today    │
│   ╱╲    ╱╲╱                  │
│  ╱  ╲╱╲╱    ← sparkline      │
│                              │
│  Cash         $3,210         │
│  Rank         #4 of 15  ▲2   │
│ ──────────────────────────── │
│  HOLDINGS                    │
│  $BRUNE  40 sh  $18.20 ▲12%  │
│  $SHERM  25 sh  $ 6.10 ▼31%  │
│  $FRDGE  60 sh  $11.40 ▲ 4%  │
│ ──────────────────────────── │
│  OPEN BETS                   │
│  Fridge spews <11pm  YES $50 │
│  Brune cries         NO $120 │
│ ──────────────────────────── │
│  📰 $KAROO buys round +10%   │
├──────────────────────────────┤
│ Home Market Bets Pokies Feed │
└──────────────────────────────┘
```

- Your own stock pinned at the top
- Latest breaking news at the bottom

---

## 3. Market (all 15 stocks)

```
┌──────────────────────────────┐
│ MARKET            ⏱ OPEN     │
│ BRUNE 15 index  $142.30 ▲3%  │
│ ──────────────────────────── │
│ Sort: [Top gainers ▾]        │
│                              │
│ $BRUNE  ★ Blucey  $18.20 ▲12%│
│ $KAROO           $13.80 ▲10% │
│ $FRDGE           $11.40 ▲ 4% │
│ $JABES           $10.90 ▲ 2% │
│ $PON             $10.05 ▲ 0% │
│ $FLAT            $ 9.80 ▼ 2% │
│ $CHZ             $ 9.10 ▼ 9% │
│ ...                          │
│ $SHERM           $ 6.10 ▼31% │
│                              │
│ (tap a stock for detail)     │
├──────────────────────────────┤
│ Home Market Bets Pokies Feed │
└──────────────────────────────┘
```

- Market status at top: OPEN or HALTED (overnight)
- Each row could have a tiny sparkline

---

## 4. Stock detail

```
┌──────────────────────────────┐
│ ←  $SHERM  (Sherm)           │
│                              │
│  $6.10   ▼ -$2.75 (-31%)     │
│                              │
│  ╲                           │
│   ╲╱╲                        │
│      ╲    ╱╲                 │
│       ╲╱╲╱  ╲___             │
│ [1h] [6h] [Today] [All]      │
│                              │
│  You own     0 shares        │
│  Shorted by  4 boys          │
│ ──────────────────────────── │
│  WHY IT MOVED                │
│  📰 Caught texting ex  -20%  │
│  🏆 Last in beer pong  -10%  │
│  🎲 "Sherm in bed <1am" YES  │
│ ──────────────────────────── │
│  ┌──────────┐  ┌──────────┐  │
│  │   BUY    │  │   SELL   │  │
│  └──────────┘  └──────────┘  │
├──────────────────────────────┤
│ Home Market Bets Pokies Feed │
└──────────────────────────────┘
```

- "Why it moved" is the fun bit: events, news and bets that hit the price

---

## 5. Buy / sell sheet (slides up)

```
┌──────────────────────────────┐
│                              │
│   (stock detail dimmed)      │
│                              │
├──────────────────────────────┤
│  BUY $SHERM        $6.10/sh  │
│                              │
│  Shares                      │
│  [ − ]      20      [ + ]    │
│                              │
│  [ $100 ] [ $500 ] [ MAX ]   │
│                              │
│  Cost        ~$122.40        │
│  Cash after  $3,087.60       │
│  Price impact  +2.1%         │
│                              │
│  ┌────────────────────────┐  │
│  │   SLIDE TO BUY  ►►►    │  │
│  └────────────────────────┘  │
└──────────────────────────────┘

        ── after trade ──

┌──────────────────────────────┐
│ ✅ Bought 20 $SHERM @ $6.12  │
│                    [ UNDO ]  │  ← 10 seconds
└──────────────────────────────┘
```

- Big preset buttons, no typing
- Slide to confirm stops drunk mis-taps
- Undo for a few seconds

---

## 6. Bets (all markets)

```
┌──────────────────────────────┐
│ BETS                 [ + New]│
│ [🔥 Trending] [New] [Mine]   │
│ ──────────────────────────── │
│ ┌──────────────────────────┐ │
│ │ Brune cries before       │ │
│ │ midnight                 │ │
│ │ YES 34¢    NO 66¢        │ │
│ │ $2.4k vol · closes 11:59p│ │
│ │ by Karoo                 │ │
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │ Fridge skulls a VB < 5s  │ │
│ │ YES 71¢    NO 29¢        │ │
│ │ $1.1k vol · closes 9:00p │ │
│ │ by Sherm                 │ │
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │ ⚠ VOTE NEEDED            │ │
│ │ Pon in bed before 1am    │ │
│ │ Result disputed. 12m left│ │
│ └──────────────────────────┘ │
├──────────────────────────────┤
│ Home Market Bets Pokies Feed │
└──────────────────────────────┘
```

- Prices shown as cents: YES 34¢ = 34% chance
- Disputes needing your vote float to the top

---

## 7. Market detail + bet sheet

```
┌──────────────────────────────┐
│ ←  Brune cries before        │
│    midnight                  │
│                              │
│  YES 34%  ███░░░░░░░         │
│                              │
│   ╱╲                         │
│  ╱  ╲__╱╲___   ← odds chart  │
│                              │
│  Volume  $2,410  · 11 punters│
│  Closes  11:59pm Fri         │
│  Created by Karoo            │
│  Resolves: "Visible tears,   │
│  witnessed by 2+ boys"       │
│ ──────────────────────────── │
│  Your position: none         │
│                              │
│ ┌───────────┐ ┌────────────┐ │
│ │ YES  34¢  │ │  NO  66¢   │ │
│ └───────────┘ └────────────┘ │
│ ──────────────────────────── │
│  Recent: Jabes YES $200      │
│          Uzzi  NO  $50       │
└──────────────────────────────┘

   ── tap YES: sheet slides up ──

┌──────────────────────────────┐
│  BUY YES @ 34¢               │
│  [ $20 ] [ $50 ] [ $100 ]    │
│  Amount  $50                 │
│  Shares  ~142 YES            │
│  Pays    $142 if YES         │
│  ┌────────────────────────┐  │
│  │   SLIDE TO PUNT  ►►►   │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

---

## 8. Create market

```
┌──────────────────────────────┐
│ ←  NEW MARKET                │
│                              │
│  The bet                     │
│  ┌────────────────────────┐  │
│  │ Fridge spews before    │  │
│  │ 11pm                   │  │
│  └────────────────────────┘  │
│                              │
│  Type                        │
│  (●) Yes / No                │
│  ( ) Pick a boy (multi)      │
│                              │
│  Who's it about? (optional)  │
│  [ Fridge ✕ ] [ + add ]      │
│                              │
│  Closes                      │
│  [ 1h ] [ 3h ] [Tonight] [⏱] │
│                              │
│  How we'll know              │
│  ┌────────────────────────┐  │
│  │ 2+ witnesses           │  │
│  └────────────────────────┘  │
│                              │
│  Seed  $200 (from your cash) │
│  ┌────────────────────────┐  │
│  │      LAUNCH MARKET     │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

- No approval: launches instantly
- Seed comes out of your cash, which stops spam

---

## 9. Resolve and dispute

```
  ── Creator, after close ──

┌──────────────────────────────┐
│ ←  Fridge spews before 11pm  │
│    CLOSED · you created this │
│                              │
│  What happened?              │
│ ┌───────────┐ ┌────────────┐ │
│ │    YES    │ │     NO     │ │
│ └───────────┘ └────────────┘ │
│  Everyone gets 15 min to     │
│  dispute.                    │
└──────────────────────────────┘

  ── Everyone else ──

┌──────────────────────────────┐
│ ←  Fridge spews before 11pm  │
│                              │
│  Karoo says: YES             │
│  Settles in  14:32           │
│                              │
│  ┌────────────────────────┐  │
│  │   DISPUTE (BULLSHIT)   │  │
│  └────────────────────────┘  │
└──────────────────────────────┘

  ── If disputed: vote ──

┌──────────────────────────────┐
│  ⚖  THE BOYS DECIDE          │
│  Fridge spews before 11pm    │
│                              │
│  Did it happen?              │
│ ┌───────────┐ ┌────────────┐ │
│ │  YES  6   │ │   NO  3    │ │
│ └───────────┘ └────────────┘ │
│  9 of 14 voted · 8m left     │
│  (Fridge can't vote)         │
└──────────────────────────────┘
```

---

## 10. Pokies

```
┌──────────────────────────────┐
│ THE POKIES                   │
│                              │
│  💰 JACKPOT  $4,820          │
│     (grows with every spin)  │
│                              │
│  ┌────────┬────────┬───────┐ │
│  │        │        │       │ │
│  │ BRUNE  │ FRIDGE │ BRUNE │ │
│  │ (face) │ (face) │ (face)│ │
│  │        │        │       │ │
│  └────────┴────────┴───────┘ │
│                              │
│  Bet   [ $10 ] [ $50 ] [$100]│
│                              │
│  ┌────────────────────────┐  │
│  │         SPIN           │  │
│  └────────────────────────┘  │
│                              │
│  3 Brunes = JACKPOT          │
│  Last win: Uzzi $400 (2m)    │
├──────────────────────────────┤
│ Home Market Bets Pokies Feed │
└──────────────────────────────┘
```

- Faces of the boys as symbols
- Big jackpot wins get announced in the Feed and on the TV

---

## 11. Feed (activity)

```
┌──────────────────────────────┐
│ FEED          [All ▾]        │
│ ──────────────────────────── │
│ 9:42p 🟢 Sherm bought 50     │
│           $BRUNE             │
│ 9:41p 🎲 Karoo created       │
│           "Fridge spews <11p"│
│ 9:39p 🎰 Uzzi won $400 on    │
│           the Pokies         │
│ 9:35p 📰 BREAKING: $SHERM    │
│           caught texting ex  │
│           -20%               │
│ 9:30p 🏆 Beer pong: Jabes &  │
│           Pon win. +15%      │
│ 9:28p 🔴 Flatty shorted      │
│           $CHZ               │
│ 9:20p ⚖  "Pon in bed <1am"   │
│           settled NO (vote)  │
├──────────────────────────────┤
│ Home Market Bets Pokies Feed │
└──────────────────────────────┘
```

- Everything everyone does, with names. The banter engine.

---

## 12. TV mode (house TV, landscape)

```
┌────────────────────────────────────────────────────────────────┐
│ BRUNE'S FINAL STAKE                     MARKET OPEN   9:42pm   │
├───────────────────────────┬────────────────────────────────────┤
│ LEADERBOARD               │  $BRUNE  $18.20 ▲12%               │
│ 1. Jabes    $16,210  ▲    │   ╱╲      ╱╲╱                      │
│ 2. Karoo    $14,900  ▲    │  ╱  ╲╱╲╱╱                          │
│ 3. Braas    $13,050  ▼    │                                    │
│ 4. Fridge   $12,480  ▲    ├────────────────────────────────────┤
│ 5. Pon      $11,900  ─    │ 🔥 HOT MARKETS                     │
│ ...                       │ Brune cries <midnight  YES 34%     │
│ 15. Sherm   $ 4,100  ▼    │ Fridge skulls VB <5s   YES 71%     │
├───────────────────────────┤ 💰 POKIES JACKPOT  $4,820          │
│ 📰 BREAKING: $SHERM caught texting ex  -20%                     │
├────────────────────────────────────────────────────────────────┤
│ ◄ $KAROO 13.80 ▲10%  $FRDGE 11.40 ▲4%  $SHERM 6.10 ▼31%  ... ◄ │
└────────────────────────────────────────────────────────────────┘
```

- Scrolling ticker along the bottom
- Breaking news and jackpot wins take over the screen for a few seconds

---

## 13. Admin panel (Flatty and Brad only)

```
┌──────────────────────────────┐
│ ←  ADMIN                     │
│                              │
│  LOG EVENT RESULT            │
│  Event  [ Beer pong     ▾ ]  │
│  Winner [ Jabes ✕ ][ Pon ✕ ] │
│  Last   [ Sherm ✕ ]          │
│  ┌────────────────────────┐  │
│  │   POST RESULT          │  │
│  └────────────────────────┘  │
│ ──────────────────────────── │
│  BREAKING NEWS               │
│  Stock  [ $SHERM ▾ ]         │
│  Move [-20][-10][+10][+20]   │
│  ┌────────────────────────┐  │
│  │ Caught texting ex      │  │
│  └────────────────────────┘  │
│  [ PUSH TO EVERYONE ]        │
│ ──────────────────────────── │
│  MARKET CONTROLS             │
│  [ HALT TRADING ] [ OPEN ]   │
│  [ Reset a player's PIN ]    │
└──────────────────────────────┘
```

- Two taps per event, built for a few beers in

---

## Push notifications (examples)

```
🔔 $BRUNE just pumped 15%. Brune won the golf.
🔔 New market: "Fridge spews before 11pm" (by Karoo)
🔔 ⚖ Vote needed: "Pon in bed before 1am" is disputed
🔔 📉 Margin call. You're under $1,000. Drink.
🔔 💰 Uzzi hit the Pokies jackpot: $4,820
🔔 🔔 Opening bell. Market open.
```

## Questions these raise

- Five tabs, or merge Feed into Home?
- Should Pokies be a tab, or hidden as a "casino" inside Bets?
- Is your own stock on Home useful, or just ego?
- Slide-to-confirm everywhere, or just for big trades?
- TV mode: one screen, or rotate between leaderboard, markets and news?
