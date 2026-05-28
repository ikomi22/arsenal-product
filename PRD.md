# PRD: Watch-Party Survival Cards

**Status:** Shipped (v1)
**Owner:** [you]
**Last updated:** 28 May 2026

-----

## 1. Problem

People who don’t follow football regularly attend watch parties — a partner’s, a friend’s, a colleague’s. The Champions League final (30 May 2026) is one such moment at scale. These guests don’t feel left out because they can’t join the *conversation*; they feel lost because they can’t follow **what is happening on the pitch and why everyone around them is reacting to it.** The moment of feeling stupid is the *stoppage* — a card, a foul, a substitution — when the room reacts to something the newcomer can’t see the meaning of.

## 2. Users (and how we know)

Primary user: a guest at a football watch party who does not follow the sport and wants to follow the match and not feel lost for ~90 minutes.

Evidence: four short interviews with friends who don’t follow football. This is a small, non-representative sample (all four were women I know personally) — findings are directional, not statistically robust, and the product is scoped accordingly.

What they actually said, vs. our initial assumption:

- **Assumption (rejected):** the core need is *social* — names to recognise, things to say.
- **Finding:** three of four led with **the rules and on-pitch events** — why a card is shown, what a foul is, why a foul outside the box “did nothing,” substitutions, the aggregate/scoreboard. Only one raised the social/commentary need.

This contradicted the initial framing and reshaped the product: the spine became the rules of *visible stoppages*, not social fluency.

## 3. The product

A single mobile-first page of 5 cards, each organised around **what the user will SEE**, not around football’s internal rule categories. Each card: the trigger (“you’ll see X”), what it means in plain language, and why people react.

Cards (weighted by evidence): (1) cards/bookings, (2) fouls and why location matters, (3) play stops / player down, (4) substitutions, (5) one commentary card (common phrases).

## 4. Explicitly out of scope (and why)

Cutting was the central product decision. Deliberately excluded:

- **Club history, squad lists, tactics, formations, transfers** — none of it is useful *during* a single match; all of it is what a “football explainer” would default to.
- **Offside** — football’s most famous source of confusion, *left out on purpose* because none of the four users raised it. Their silence outranked football’s conventions. Adding it would have been reinserting my assumptions over their evidence.

Scope rule applied throughout: *if it isn’t useful while sitting on the sofa during the match, it’s cut.*

## 5. Use of AI (deliberate)

AI was used for **tone and register translation** — rewriting real football knowledge for a zero-background reader at the right reading level without condescension. AI was **not** trusted for facts: every factual claim (rules, terminology) was human-verified before shipping. Rationale: a confident-but-wrong fact at a watch party causes the exact harm the product exists to prevent — making the user feel *more* lost. The cost of a wrong fact is asymmetric, so facts get human verification; tone does not.

## 6. Success criteria

This is a portfolio/discovery artifact, not a commercial product. Success =

- one new fan reports the cards helped them follow the match;
- the *decision trail* (discovery → cut list → AI stance) is legible to a non-football reader as transferable product thinking.

Explicit non-goals: traffic, retention, virality. Those would be the wrong metrics for what this is.

## 7. Build constraints

Single static page, no backend, no live data, no fetched content — chosen so that nothing can fail in front of the audience and the broken-but-shippable version is always available. the value is in the decisions, but the engineering could be slightly impressive too. 