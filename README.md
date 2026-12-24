# Brune's Final Stake

The trading and betting game for Brune's bucks weekend.

- 15 boys, 15 stocks
- Everyone starts with $10,000 of fake cash
- Win events, back bets and pump your mates to move prices
- Highest net worth on Sunday morning wins

Full mechanics, listings and MVP scope are in [`CONCEPT.md`](CONCEPT.md).

## Status

Concept stage. Nothing built yet.

## Stack

- Vanilla HTML, CSS and JS (no build step)
- Supabase for live shared data
- Hosted on GitHub Pages

## Running locally

Once there's code:

```bash
git clone https://github.com/f1atty/final-stake.git
cd final-stake
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Working on it

- Branch per feature, merge via pull request. Don't push straight to `main`.
- Supabase keys: see `CLAUDE.md`. Never commit the service role key.

## Who's building it

| Who | Area |
|-----|------|
| Flatty | TBC |
| Brad | TBC |
