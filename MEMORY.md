# MEMORY.md — Project context & history

General context file for AI agents and future-me. This is the "why and what we've
learned" companion to CLAUDE.md (which holds the "what and how" spec). Read both.

> **Pivot (2026-06-11):** prototype phase redirected — current prototype is a
> **modern shopping app, nothing more**. Looks like Myntra/Zara; the only
> mechanic is a flash-sale countdown that adding-to-cart extends (+4s per add).
> No receipt-core, no tags/mults/coupons for this rung — those stay parked
> below with the SPREE roguelike direction, not deleted. Spec: `SPEC.md`.
> Build target: `prototypes/sale.html`. The earlier rush/shelf prototype files
> were not migrated to this machine.

## The big idea

Building a dopamine app — fake-but-satisfying activities, inspired by the Korean
trend (fake shopping apps, virtual smoke break sites, fake order tracking). The core
insight from that trend: removing the transaction removes the hesitation — the
browsing/anticipation IS the pleasure, and the purchase was just where it used to stop.
Anticipation > reward, neurologically.

Goal: bring this to India first (not India-locked), with a far higher craft bar than
the janky Korean web toys. This is an actual side project with shipping intent,
not a portfolio piece.

## Where we landed (current direction)

**SPREE** — a shopping-spree roguelike. One sentence: "You have ₹50,000 — build a
haul WORTH ₹1,00,000." Balatro's loop in shopping clothes: tag-match multipliers,
restocks as the action economy, coupons as jokers, 3 escalating stores, receipt as
the live score UI. Strategy chosen: one hero mechanic, not a suite of toys.

## The journey (so this doesn't get re-litigated)

1. Started broad: explored the whole Korean dopamine-app space + MrBeast timed-spree
   energy + Stake/casino presentation + Not Boring craft + growth.design psychology.
   Generated a suite of ideas (see "Parked ideas" below). Chose ONE hero mechanic.
2. First direction: "Haul Rush" — 90s timed sprees, daily variable budgets, reveal,
   share card. MrBeast energy.
3. Asked: what makes Balatro addictive, can we borrow it? Answer reshaped the game:
   synergy discovery > time pressure. Timer DROPPED from the core (synergy thinking
   dies under a clock); scarcity (budget + restocks) is the tension instead. Timed
   mode survives only as a possible daily side-mode.
4. Simplified hard: 4 tags, one combo rule (pair ×2, triple ×3), 6 coupons,
   one-line rules only.
5. Built 3 prototypes as a complexity ladder to find the fun floor:
   rush.html (arcade) ✅ · shelf.html (puzzle) ✅ · run.html (mini-roguelike) ⬜.
   *(Files lost in machine move — see machine note above; specs now in `plans/`.)*

## Decisions made (and why)

- Balatro principles, not Balatro systems. Every mechanic must use shopping
  vocabulary. If it needs an abstract word, it's wrong.
- Receipt = score UI. Player never does math; the receipt makes it visible.
- Worth vs spend gap is the scoring fantasy ("genius shopper"), not points.
- Wordle model: daily seed shared by everyone → comparable, postable results.
- Failure ends on a reward (the reveal). Keeps one foot in the comfort genre.
- Fabricated catalog, never scraped. Legal + funnier + tunable rarity/comedy.
- Vanilla single-file prototypes first, React/Framer only after the fun is proven.
- Mobile-web first — zero install friction, link-shareable (needed for
  challenge-link growth loop later).

## The ethics/strategy line (settled, don't reopen)

"Addictive" here = Balatro-style mechanical compulsion, which needs zero dark
patterns. Borrowing Stake's presentation (live ticker, drops, multiplier feel) is
fine; its compulsion machinery (near-misses, loss-chasing, real-money reflexes) is
banned — both ethically and because India's real-money-gaming crackdown + app store
policies make casino-adjacent mechanics a business risk. Brand promise: the rush,
guilt-free.

## My preferences & working style

- Design-engineer; the craft/feel layer is the moat — Not Boring-grade juice,
  fluid-interaction-design skill governs all motion (7 laws, mult-stamp signature
  moment, prefers-reduced-motion always).
- Aesthetic: distinctive over safe. Current identity = thermal-receipt-core (deep
  market green, paper receipt, sticker yellow/red). No generic SaaS look, no
  AI-default cream-serif-terracotta.
- Tone in product copy: casual, playful, Indian-flavored ("Run it back",
  "Thrift god", "Ghar sweet ghar"). Hinglish welcome where it lands.
- Ship-fast loop: prototype → feel it → keep/kill. One layer at a time, measure each.
- Workflow: Claude Code for planning, Cursor Composer for implementation, late-night
  ship-it sessions. Keep files dependency-free until architecture is earned.
- References I rate: Balatro (LocalThunk), Family wallet motion, Rauno Freiberg,
  Emil Kowalski, Not Boring apps, growth.design case studies.

## Things tried / explored / rejected

- ❌ 10-minute spree length → too long; 90s, then dropped timer from core entirely.
- ❌ Suite-of-web-toys launch strategy → rejected for one hero mechanic.
- ❌ Scraping real catalogs (Amazon/Flipkart) → legal risk, less creative control.
- ❌ Percentage bonuses (+100%) → always show ×2; multipliers are felt, not read.
- ❌ Complex coupon rules needing tooltips → one plain line or rewrite.
- ❌ Casino mechanics port (near-miss, real-money skin potential) → banned, see above.

## Parked ideas (good, just not now)

- **Order Theater** — multi-day fake delivery tracking. Strongest pure-retention
  concept of everything explored (Zeigarnik open loop across days). Revisit post-v1,
  possibly as product #2.
- **Chai/Sutta Break room** — ambient co-presence, Indian office culture. Product #3.
- **Tatkal Simulator** — you always get the ticket. Marketing stunt potential.
- **Haul Rush daily timed mode** — bolt-on mode for SPREE later, not core.
- **AI roast on share card** — v1.5, likely the viral hook.
- **Wallet decks, boss stores, mystery crates** — v2/v3 depth, sequenced in CLAUDE.md.

## Open questions (next playtests should answer)

1. Which prototype rung is the fun floor — does the arcade version even need to exist?
2. Is store-3 economy actually reachable-but-tight? (Sanity math in CLAUDE.md §5.)
3. Does tag-matching teach itself in run 1 without any text? Watch a friend play.
4. Name: SPREE vs Haul Rush vs something with more meme energy (Paisa Phek?).
