# Design Spec: Follow the Match

**Date:** 27 May 2026
**Status:** Approved for implementation
**Ship target:** Before 30 May 2026, 5:00 PM (Champions League Final)

---

## Context

A single-use reference page for non-football guests at a Champions League Final watch party. The problem (from PRD): guests feel lost during stoppages — a card, a foul, a substitution — not because they can't join the conversation, but because they can't follow what's happening on the pitch.

This is a portfolio artefact: the product decisions matter as much as the product itself.

---

## Match Details

- **Event:** UEFA Champions League Final
- **Teams:** PSG (Paris) vs Arsenal (London)
- **Venue:** Budapest
- **Date:** 30 May 2026
- **Kick-off:** 5:00 PM

---

## Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Visual style | Bold/Graphic — white base, strong sans-serif, colour-coded tags | Scannable in a dim room, app-like, not "sporty" |
| Navigation | Accordion — all 5 topics visible, tap to expand | User sees all topics at once and taps the one that just happened |
| Header | CL-style dark navy hero, match-first layout | Contextually anchored; looks strong as a portfolio piece |
| Colour tags | Real football colours per topic | Yellow pill for yellow card, red for red — maps to what the user literally sees on the pitch |
| Platform | Single static HTML file, no backend | Nothing can fail during the match; always shippable |
| Viewport | Mobile-first, optimised for phone in hand | Primary use: guest reaches for phone mid-match |

---

## Structure

```
[Hero panel — CL navy]
  UEFA Champions League Final
  PSG vs Arsenal
  Budapest · 30 May 2026 · 5:00 PM
  "Something happened — tap a topic below"

[Accordion — white/light]
  1. Cards & bookings     [collapsed]
  2. Fouls                [collapsed]
  3. Player down          [collapsed]
  4. Substitutions        [collapsed]
  5. Commentary           [collapsed]
```

All items collapsed on load. One tap expands; tapping another closes the open one.

---

## Visual Spec

### Palette

| Role | Value |
|---|---|
| Hero background | `#0a1640` → `#05102b` (linear gradient) |
| Hero text | `#ffffff` |
| Hero gold accent (VS, venue) | `#c9a84c` |
| Hero secondary text | `#8899bb` |
| Card background | `#ffffff` |
| Card border (active/expanded) | `#111111` 1.5px |
| Card border (collapsed) | `#e5e7eb` 1px |
| Body text | `#333333` |
| Secondary text | `#888888` |
| Page background | `#f9fafb` |

### Colour tags per topic

| Topic | Tag label | Tag colour |
|---|---|---|
| Cards & bookings | Yellow = Warning | `#fef08a` bg / `#713f12` text |
| Cards & bookings | Red = Sent off | `#fca5a5` bg / `#7f1d1d` text |
| Fouls | Free kick | `#fed7aa` bg / `#7c2d12` text |
| Fouls | Penalty | `#f97316` bg / `#ffffff` text |
| Player down | Play stopped | `#bfdbfe` bg / `#1e3a5f` text |
| Substitutions | Player swap | `#bbf7d0` bg / `#14532d` text |
| Commentary | Phrase | `#e9d5ff` bg / `#4c1d95` text |

### Typography

- Font: `system-ui, -apple-system, sans-serif` (no external font load — no failure risk)
- Topic label (collapsed): 9px, uppercase, letter-spacing 2px, `#aaa`
- Topic title (collapsed): 13px, font-weight 700, `#111`
- Body copy (expanded): 13–14px, line-height 1.6, `#333`
- Tag text: 10px, font-weight 700

### Mobile optimisations

- Minimum tap target: 48px height on all accordion headers
- Font size floor: 12px (no smaller)
- Padding: 16px horizontal page margin
- Max content width: 480px, centred on larger screens
- No hover states — touch only
- Viewport meta tag: `width=device-width, initial-scale=1`
- No horizontal scroll

---

## The 5 Accordion Topics

Content is human-written and verified (per PRD: AI used for tone only, facts are human-verified).

### 1. Cards & bookings
**Trigger:** Referee holds up a coloured card
**Tags:** Yellow = Warning · Red = Sent off
**Explains:** What a booking is, why two yellows = red, why the room reacts

### 2. Fouls
**Trigger:** Referee blows the whistle, players stop
**Tags:** Free kick · Penalty (if in the box)
**Explains:** What a foul is, why location changes the consequence (box = penalty kick)

### 3. Player down
**Trigger:** A player is on the ground, play may or may not stop
**Tags:** Play stopped
**Explains:** Why play sometimes continues, when it stops, what "time wasting" means

### 4. Substitutions
**Trigger:** A player walks off, another comes on; board held up on the sideline
**Tags:** Player swap
**Explains:** Why teams do this (tactics, fatigue, injury), the 5-sub rule

### 5. Commentary phrases
**Trigger:** Someone in the room says something you don't understand
**Tags:** Phrase
**Explains:** 4–5 common phrases: "in behind," "on the ball," "press," "aggregate" (if applicable)

---

## What's Out of Scope

Per PRD — not included:
- Offside (not raised by any user interviewed)
- Club history, squad lists, formations, transfers
- Live data of any kind
- Sharing, login, analytics

---

## Verification

- Open the file on a real phone browser (not desktop emulator)
- Test each accordion item: tap opens, tap again closes, tapping a second item closes the first
- Check all 5 topics render and expand correctly
- Confirm no horizontal scroll on 375px viewport (iPhone SE)
- Confirm tap targets feel comfortable (not fiddly)
- Read through all copy as a non-football person — does it land?
