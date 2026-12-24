# Build options: native app vs web app

Two ways to build Brune's Final Stake. To decide together (Flatty + Brad).

## Must-haves (both options)

- Works on **iPhone and Android**
- **Live:** a trade on one phone shows on all 15 phones within a second
- **Saved:** progress survives phones dying, closing the app and going to sleep
- Push notifications ("$BRUNE down 20%", "New market", "Dispute: vote now")

## Same in both: the backend

Live updates and saved progress need a central backend. Phones can't share data with each other directly.

**Supabase** (free tier is plenty for 15 people):

| Piece | What it does |
|-------|--------------|
| Database (Postgres) | Stores players, stocks, prices, trades, markets, pokies jackpot |
| Realtime | Pushes every change to all phones instantly |
| Database functions | Run trades, pricing and payouts on the server, so nobody can cheat from their phone |
| Auth | Name + PIN login, remembers you on your phone |
| Edge functions | Send push notifications |

The backend doesn't change between options, so it can be built first while we decide on the frontend.

---

## Option A: Real app (iPhone + Android)

**Built with:** Expo (React Native + TypeScript) + Supabase

**How the boys get it**
- iPhone: install via **TestFlight** (Apple's beta app) from a link
- Android: download the app file (APK) from a link, or via Google Play internal testing

**Pros**
- Feels like a real trading app: smooth, fast, proper home screen icon
- Reliable push notifications
- Haptics and native animations (great for the Pokies)
- Bragging rights: Brune gets his own app

**Cons**
- Costs: Apple Developer Program about AUD $149/year. Google Play about USD $25 one-off (or skip it and share the APK directly).
- Lead time: Apple enrolment can take days, and the first TestFlight build needs Apple beta review (usually about a day)
- Install friction: each boy installs TestFlight first. Some won't, or will forget their Apple ID password on the night.
- Changes need a new build (Expo can push small JS updates over the air, which helps)
- More setup and moving parts to learn

**Best if:** the weekend is 2+ months away and "a real app" is part of the gift.

---

## Option B: Web app (link, add to home screen)

**Built with:** React + TypeScript (Vite) + Supabase, hosted free (GitHub Pages or Vercel)

**How the boys get it**
- Send one link in the group chat, tap "Add to Home Screen". Done. Same on iPhone and Android.

**Pros**
- Free (no Apple or Google fees)
- Zero install friction, works on every phone in seconds
- Fix bugs live during the weekend: push a change and everyone has it on refresh
- Faster to build and test
- Push notifications still work: Android fully, iPhone (iOS 16.4+) once the app is added to the home screen

**Cons**
- Feels slightly less "real" than a native app
- iPhone notifications only work after "Add to Home Screen" (need to walk the boys through it)
- No haptics on iPhone, and animations are a bit less smooth

**Best if:** the weekend is under 2 months away, or reliability on the night matters most.

---

## Side by side

| | A: Real app | B: Web app |
|---|---|---|
| iPhone + Android | Yes | Yes |
| Live across all phones | Yes (Supabase) | Yes (Supabase) |
| Progress saved | Yes | Yes |
| Cost | ~AUD $150-190 | Free |
| Time to first test | Weeks (Apple steps) | Days |
| Install effort for the boys | TestFlight + install | Tap a link |
| Push notifications | Rock solid | Good (iPhone needs home screen add) |
| Fix bugs mid-weekend | Over-the-air updates for most fixes | Instant |
| "Wow" factor | High | Medium |

## Upgrade path

- **Start with B, upgrade later:** the backend carries over 100%, the screens get rebuilt. Or wrap the web app with Capacitor to get it on the App Store with minimal rework.
- **Start with A:** Expo can also produce a web version, so there's a fallback for anyone who can't install.

## Recommendation

- **Default: Option B.** 15 boys at a bucks, half drunk, mixed phones: the link that just works beats the slicker app nobody installed.
- **Go A if** there's lots of lead time and the real-app factor matters. Do the Apple enrolment straight away if so.
- **Either way:** build the Supabase backend first, since it's identical in both.

## To decide

- [ ] Weekend dates (drives everything)
- [ ] A or B
- [ ] Who sets up Supabase (and the Apple account, if A)

_Costs and Apple timings are approximate. Check Apple's and Google's current pricing before committing._
