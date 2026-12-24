# CLAUDE.md

Guidance for Claude Code (and humans) working in this repo.

## Project

**Brune's Final Stake**: a stock market and betting game for Brune's bucks weekend (15 boys, 2-night house stay). Each boy is a stock, events and bets move prices, and the highest net worth at the end wins.

- `CONCEPT.md` is the source of truth for mechanics, the 15 listings, MVP scope and open inputs. Read it before building anything.
- Built by Flatty and Brad. Keep it a surprise: never put Brune's contact details or anything that would tip him off in the repo.

## Stack (agreed, don't change without both builders agreeing)

- **Frontend:** vanilla HTML, CSS and JS. No framework, no build step.
- **Backend:** Supabase (Postgres + realtime) for shared state: prices, trades, bets, results.
- **Hosting:** GitHub Pages from `main`.
- **Login:** pick your name + 4-digit PIN. No email accounts.

## Rules

- **Fake money only.** No real-money features, payments or payout logic.
- **Mobile first.** Built for drunk thumbs on phones: big buttons, minimal typing, an undo on trades.
- **MVP first.** Phase 2 features (see `CONCEPT.md`) only once the MVP works end to end.
- **Secrets:** the Supabase anon key may live in frontend code, but only with row-level security on. The service role key must never be committed. Use `.env` (gitignored).
- Australian English. No em dashes.

## Workflow

- Don't push straight to `main`. Make a branch per feature (`feature/trading`, `feature/bets`) and merge via pull request.
- Pull `main` before starting work, and keep PRs small.
- Stick to your own area to avoid conflicts. If you need to touch shared files (e.g. the shared styles or Supabase schema), say so in the PR.
- Update `CONCEPT.md` when mechanics change, so both builders' Claudes stay in sync.
