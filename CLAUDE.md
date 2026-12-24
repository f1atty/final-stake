# CLAUDE.md

Guidance for Claude Code (and humans) working in this repo.

## Project

**Brune's Final Stake**: a stock market and betting game for Brune's bucks weekend (15 boys, 2-night house stay). Each boy is a stock, events and bets move prices, and the highest net worth at the end wins.

- `CONCEPT.md` is a **working draft**, not final. Mechanics, scope and names are open for input from both builders. Read it for context, but don't treat anything in it as locked.
- Built by Flatty and Brad. Keep it a surprise: never put Brune's contact details or anything that would tip him off in the repo.

## Stack (proposed, TBC with Brad)

- **Must work on iPhone and Android**, live across all 15 phones, with progress saved centrally
- **Backend (agreed in both options):** Supabase (Postgres, realtime, auth, edge functions)
- **Frontend:** two options in `OPTIONS.md` (A: Expo native app, B: React web app). Not decided yet.
- **Accounts:** 15 pre-made Supabase Auth accounts (nickname + generated code, fake internal emails). Every action is stored against the player. See Accounts in `CONCEPT.md`.
- Don't start building until the stack is confirmed.

## Rules

- **Fake money only.** No real-money features, payments or payout logic.
- **Mobile first.** Built for drunk thumbs on phones: big buttons, minimal typing, an undo on trades.
- **MVP first.** Phase 2 features (see `CONCEPT.md`) only once the MVP works end to end.
- **Logins:** the repo is public. The generated player logins live only in `logins.csv` (gitignored) and in Supabase, never in code or docs.
- **Secrets:** the Supabase anon key may live in frontend code, but only with row-level security on. The service role key must never be committed. Use `.env` (gitignored).
- Australian English. No em dashes.

## Workflow

- Don't push straight to `main`. Make a branch per feature (`feature/trading`, `feature/bets`) and merge via pull request.
- Pull `main` before starting work, and keep PRs small.
- Stick to your own area to avoid conflicts. If you need to touch shared files (e.g. the shared styles or Supabase schema), say so in the PR.
- Update `CONCEPT.md` when mechanics change, so both builders' Claudes stay in sync.
