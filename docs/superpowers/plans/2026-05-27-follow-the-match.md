# Follow the Match — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single static HTML page that helps non-football guests follow the PSG vs Arsenal Champions League Final in real time.

**Architecture:** Everything lives in one `index.html` file — HTML, CSS, and JS all inline. No build step, no external dependencies, no network requests. Nothing can fail in front of the audience. The page is mobile-first (375px primary target) with a CL-style dark navy hero panel and a tap-to-expand accordion of 5 football rule cards.

**Tech Stack:** HTML5, CSS3, vanilla JS (no frameworks, no libraries)

---

## File Structure

| File | Responsibility |
|---|---|
| `index.html` | Everything: markup, styles, accordion behaviour, all content |

That's it. One file.

---

### Task 1: Page skeleton + hero panel

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html` with viewport, base reset, and the CL hero panel**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0a1640">
  <title>Follow the Match</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: #f9fafb;
      color: #111;
      min-height: 100dvh;
    }

    .page {
      max-width: 480px;
      margin: 0 auto;
      padding: 16px 16px 48px;
    }

    /* ── Hero ─────────────────────────────────────── */
    .hero {
      background: linear-gradient(160deg, #0a1640 0%, #05102b 100%);
      border-radius: 16px;
      padding: 24px 20px 20px;
      color: #fff;
      position: relative;
      overflow: hidden;
      margin-bottom: 16px;
    }

    .hero::before {
      content: '✦';
      position: absolute;
      top: -12px;
      right: -8px;
      font-size: 90px;
      color: #fff;
      opacity: 0.06;
      line-height: 1;
      pointer-events: none;
    }

    .hero::after {
      content: '✦';
      position: absolute;
      bottom: 8px;
      left: -24px;
      font-size: 110px;
      color: #fff;
      opacity: 0.04;
      line-height: 1;
      pointer-events: none;
    }

    .hero-label {
      font-size: 10px;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      color: #8899bb;
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .hero-label span { color: #c9a84c; }

    .hero-teams {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 18px;
    }

    .hero-team {
      flex: 1;
      text-align: center;
    }

    .hero-team-name {
      font-size: 28px;
      font-weight: 900;
      letter-spacing: -1px;
      line-height: 1;
      background: linear-gradient(180deg, #fff 60%, #8899bb);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-team-city {
      font-size: 9px;
      color: #5a6a8a;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-top: 4px;
    }

    .hero-vs {
      padding: 0 12px;
      font-size: 11px;
      font-weight: 700;
      color: #c9a84c;
      letter-spacing: 3px;
    }

    .hero-meta {
      border-top: 1px solid rgba(255,255,255,0.08);
      padding-top: 14px;
      display: flex;
      justify-content: space-between;
      margin-bottom: 16px;
    }

    .hero-meta-item {
      text-align: center;
    }

    .hero-meta-label {
      font-size: 9px;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      color: #5a6a8a;
      margin-bottom: 3px;
    }

    .hero-meta-value {
      font-size: 12px;
      font-weight: 600;
      color: #fff;
    }

    .hero-meta-value.gold { color: #c9a84c; }

    .hero-desc {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 8px;
      padding: 10px 12px;
      font-size: 12px;
      color: #8899bb;
      line-height: 1.5;
    }
  </style>
</head>
<body>
  <div class="page">

    <div class="hero">
      <div class="hero-label">
        <span>✦</span> UEFA Champions League Final <span>✦</span>
      </div>
      <div class="hero-teams">
        <div class="hero-team">
          <div class="hero-team-name">PSG</div>
          <div class="hero-team-city">Paris</div>
        </div>
        <div class="hero-vs">VS</div>
        <div class="hero-team">
          <div class="hero-team-name">Arsenal</div>
          <div class="hero-team-city">London</div>
        </div>
      </div>
      <div class="hero-meta">
        <div class="hero-meta-item">
          <div class="hero-meta-label">Venue</div>
          <div class="hero-meta-value gold">Budapest</div>
        </div>
        <div class="hero-meta-item">
          <div class="hero-meta-label">Date</div>
          <div class="hero-meta-value">30 May 2026</div>
        </div>
        <div class="hero-meta-item">
          <div class="hero-meta-label">Kick-off</div>
          <div class="hero-meta-value">5:00 PM</div>
        </div>
      </div>
      <div class="hero-desc">
        Something happened and the room reacted. Tap a topic below — plain-language explanations, no football knowledge needed.
      </div>
    </div>

    <!-- accordion goes here in Task 2 -->

  </div>
</body>
</html>
```

- [ ] **Step 2: Open in browser and verify hero**

Open `index.html` in Chrome. Resize to 375px width (DevTools → iPhone SE). Verify:
- Dark navy gradient hero with star decorations
- PSG vs Arsenal with gradient team names
- Gold "VS", gold Budapest, white date/time
- Frosted description box at bottom of hero
- No horizontal scroll

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: page skeleton and CL hero panel"
```

---

### Task 2: Accordion — structure and styles

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add accordion CSS inside the `<style>` block, after `.hero-desc` styles**

```css
    /* ── Accordion ────────────────────────────────── */
    .accordion {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .accordion-item {
      background: #fff;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      overflow: hidden;
      transition: border-color 0.15s;
    }

    .accordion-item.open {
      border-color: #111;
      border-width: 1.5px;
    }

    .accordion-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 16px;
      min-height: 56px;
      cursor: pointer;
      user-select: none;
      touch-action: manipulation;
      -webkit-tap-highlight-color: transparent;
    }

    .accordion-header-text {}

    .accordion-topic {
      font-size: 9px;
      color: #aaa;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 3px;
    }

    .accordion-title {
      font-size: 14px;
      font-weight: 700;
      color: #111;
    }

    .accordion-item:not(.open) .accordion-title {
      color: #999;
      font-weight: 500;
      font-size: 13px;
    }

    .accordion-item:not(.open) .accordion-topic {
      color: #ccc;
    }

    .accordion-chevron {
      font-size: 12px;
      color: #ccc;
      transition: transform 0.2s, color 0.15s;
      flex-shrink: 0;
      margin-left: 12px;
    }

    .accordion-item.open .accordion-chevron {
      transform: rotate(180deg);
      color: #111;
    }

    .accordion-body {
      display: none;
      padding: 0 16px 16px;
      border-top: 1px solid #f0f0f0;
    }

    .accordion-item.open .accordion-body {
      display: block;
    }

    .tags {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      margin-bottom: 12px;
      padding-top: 14px;
    }

    .tag {
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 0.3px;
    }

    .accordion-body p {
      font-size: 14px;
      color: #333;
      line-height: 1.65;
      margin-bottom: 10px;
    }

    .accordion-body p:last-child { margin-bottom: 0; }

    .accordion-body .note {
      font-size: 12px;
      color: #888;
      border-top: 1px solid #f5f5f5;
      padding-top: 10px;
      margin-top: 10px;
      font-style: italic;
    }
```

- [ ] **Step 2: Replace the `<!-- accordion goes here -->` comment with accordion HTML (5 collapsed items, no content yet)**

```html
    <div class="accordion">

      <div class="accordion-item" id="item-cards">
        <div class="accordion-header">
          <div class="accordion-header-text">
            <div class="accordion-topic">Cards &amp; bookings</div>
            <div class="accordion-title">Yellow card / Red card</div>
          </div>
          <div class="accordion-chevron">▼</div>
        </div>
        <div class="accordion-body">
          <!-- content in Task 4 -->
        </div>
      </div>

      <div class="accordion-item" id="item-fouls">
        <div class="accordion-header">
          <div class="accordion-header-text">
            <div class="accordion-topic">Fouls</div>
            <div class="accordion-title">Why location changes everything</div>
          </div>
          <div class="accordion-chevron">▼</div>
        </div>
        <div class="accordion-body">
          <!-- content in Task 4 -->
        </div>
      </div>

      <div class="accordion-item" id="item-down">
        <div class="accordion-header">
          <div class="accordion-header-text">
            <div class="accordion-topic">Player down</div>
            <div class="accordion-title">When play stops for a player</div>
          </div>
          <div class="accordion-chevron">▼</div>
        </div>
        <div class="accordion-body">
          <!-- content in Task 4 -->
        </div>
      </div>

      <div class="accordion-item" id="item-subs">
        <div class="accordion-header">
          <div class="accordion-header-text">
            <div class="accordion-topic">Substitutions</div>
            <div class="accordion-title">Swapping a player out</div>
          </div>
          <div class="accordion-chevron">▼</div>
        </div>
        <div class="accordion-body">
          <!-- content in Task 4 -->
        </div>
      </div>

      <div class="accordion-item" id="item-commentary">
        <div class="accordion-header">
          <div class="accordion-header-text">
            <div class="accordion-topic">Commentary</div>
            <div class="accordion-title">Words you'll hear explained</div>
          </div>
          <div class="accordion-chevron">▼</div>
        </div>
        <div class="accordion-body">
          <!-- content in Task 4 -->
        </div>
      </div>

    </div>
```

- [ ] **Step 3: Verify in browser (375px)**

All 5 items visible, collapsed, grey text. Borders are thin and light. No content visible below headers. Chevrons pointing down.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: accordion structure and styles"
```

---

### Task 3: Accordion — tap behaviour

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add JS just before `</body>`**

```html
  <script>
    const headers = document.querySelectorAll('.accordion-header');

    headers.forEach(header => {
      header.addEventListener('click', () => {
        const item = header.closest('.accordion-item');
        const isOpen = item.classList.contains('open');

        // close all
        document.querySelectorAll('.accordion-item').forEach(i => i.classList.remove('open'));

        // open this one if it was closed
        if (!isOpen) item.classList.add('open');
      });
    });
  </script>
```

- [ ] **Step 2: Verify accordion behaviour in browser**

- Tap "Yellow card / Red card" → item expands (body visible), border goes dark, chevron rotates
- Tap it again → collapses
- Tap a second item → first closes, second opens
- Only one item open at a time

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: accordion tap-to-expand behaviour"
```

---

### Task 4: Card content — all 5 topics

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Replace `<!-- content in Task 4 -->` inside `#item-cards` with:**

```html
          <div class="tags">
            <span class="tag" style="background:#fef08a;color:#713f12;">Yellow = Warning</span>
            <span class="tag" style="background:#fca5a5;color:#7f1d1d;">Red = Sent off</span>
          </div>
          <p>A yellow card is a formal warning from the referee. Two yellows in the same match equals a red — and a red card means the player is immediately sent off and cannot be replaced. Their team plays the rest of the match with ten players.</p>
          <p>When someone gets a yellow, the room tenses because that player is now one bad tackle away from ruining the match for their team.</p>
          <p class="note">A straight red card — no yellow first — can be given for serious foul play or violent conduct.</p>
```

- [ ] **Step 2: Replace `<!-- content in Task 4 -->` inside `#item-fouls` with:**

```html
          <div class="tags">
            <span class="tag" style="background:#fed7aa;color:#7c2d12;">Free kick</span>
            <span class="tag" style="background:#f97316;color:#fff;">Penalty</span>
          </div>
          <p>A foul is illegal physical contact — tripping, pushing, holding. The referee stops play and gives the other team a free kick from the spot of the foul.</p>
          <p>Location is everything. Outside the penalty box: a free kick, usually taken from far enough out that scoring is hard. Inside the penalty box: a penalty kick — one player against the goalkeeper from 12 yards. Penalties score around 75% of the time. That's why a foul in the box causes such a reaction.</p>
          <p class="note">The penalty box is the large rectangle in front of each goal. If you're not sure where it is, watch where the goalkeeper stands.</p>
```

- [ ] **Step 3: Replace `<!-- content in Task 4 -->` inside `#item-down` with:**

```html
          <div class="tags">
            <span class="tag" style="background:#bfdbfe;color:#1e3a5f;">Play stopped</span>
          </div>
          <p>When a player goes down, the referee decides whether to stop play or wave it on. If the team with the ball has an opportunity, play continues — stopping it would be unfair to them. The referee will stop it when the ball goes out or the opportunity ends.</p>
          <p>If it's a genuine injury and play stops, the team that didn't cause the stoppage gets the ball back. By convention, they usually return it to the other team as a sporting gesture.</p>
          <p class="note">"Time wasting" is when a player stays down longer than needed to eat up the clock. The crowd will boo. It works.</p>
```

- [ ] **Step 4: Replace `<!-- content in Task 4 -->` inside `#item-subs` with:**

```html
          <div class="tags">
            <span class="tag" style="background:#bbf7d0;color:#14532d;">Player swap</span>
          </div>
          <p>Each team can make up to 5 substitutions per match. A board on the sideline shows the number of the player coming off and the player coming on. The player coming off walks to the bench; they cannot return.</p>
          <p>Teams substitute for three reasons: fatigue (a tired player is slower and makes more mistakes), tactics (changing the game plan to chase a goal or defend a lead), or injury.</p>
          <p class="note">Late substitutions are often a signal: if a team brings on a striker with 10 minutes left, they're chasing the game. If they bring on a defender, they're protecting a lead.</p>
```

- [ ] **Step 5: Replace `<!-- content in Task 4 -->` inside `#item-commentary` with:**

```html
          <div class="tags">
            <span class="tag" style="background:#e9d5ff;color:#4c1d95;">Phrase</span>
          </div>
          <p><strong>"In behind"</strong> — a ball played over or past the defensive line for a striker to run onto. "He played it in behind the defence" means the pass skipped over the defenders.</p>
          <p><strong>"Press" / "pressing"</strong> — rushing the team with the ball to force a mistake. "They're pressing high" means they're doing this in the opponent's half.</p>
          <p><strong>"Set piece"</strong> — any restart from a dead ball: a free kick, corner, or throw-in. Teams practise these because they're planned opportunities to score.</p>
          <p><strong>"Extra time"</strong> — if it's 90 minutes and still level, they play two more 15-minute periods. This is a knockout final, so someone must win today.</p>
          <p class="note">"On the ball" means a player is skilled with the ball at their feet, or simply that they have possession right now.</p>
```

- [ ] **Step 6: Verify all 5 cards in browser**

Expand each card one at a time. Check:
- Tags appear at top with correct colours
- Copy is readable at 14px
- Note (italic, grey) appears at the bottom where included
- No overflow or clipping

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: all 5 accordion cards with content and colour tags"
```

---

### Task 5: Mobile polish

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add smooth chevron animation CSS — replace `.accordion-chevron` transition line with:**

Ensure `.accordion-chevron` has:
```css
    .accordion-chevron {
      font-size: 12px;
      color: #ccc;
      transition: transform 0.2s ease, color 0.15s;
      flex-shrink: 0;
      margin-left: 12px;
      will-change: transform;
    }
```

- [ ] **Step 2: Add `strong` styling inside `<style>`**

```css
    .accordion-body strong {
      font-weight: 700;
      color: #111;
    }
```

- [ ] **Step 3: Add a thin footer below the accordion, inside `.page` div, after the accordion**

```html
    <p style="text-align:center;font-size:11px;color:#ccc;margin-top:32px;letter-spacing:1px;">
      Follow the Match &mdash; UCL Final 2026
    </p>
```

- [ ] **Step 4: Full mobile verification at 375px (iPhone SE)**

Open DevTools → set to iPhone SE (375×667). Check:
- No horizontal scroll (scroll vertically only)
- All accordion headers are at least 56px tall (easy to tap)
- Smallest text (tags, topic labels) is readable
- Hero panel doesn't clip any text
- Expanding a card doesn't jump the page unexpectedly

- [ ] **Step 5: Check at 390px (iPhone 14) and 414px (iPhone Plus)**

Expand each viewport size. Confirm layout holds, no gaps or odd spacing.

- [ ] **Step 6: Final read-through**

Expand each card and read the copy as if you have zero football knowledge. Does it make sense? Does it answer the question "why is the room reacting right now"?

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feat: mobile polish, footer, strong tag styling"
```

---

## Verification Checklist

After all tasks complete, run through this before calling it done:

- [ ] Open on a real phone (not just DevTools emulation)
- [ ] Tap every accordion item — opens and closes correctly
- [ ] Only one item open at a time
- [ ] No horizontal scroll on any phone viewport
- [ ] Hero reads clearly: PSG vs Arsenal, Budapest, 30 May, 5:00 PM
- [ ] All 5 tag colours display correctly
- [ ] Copy passes the "no football knowledge" read test
- [ ] Page title in browser tab reads "Follow the Match"
- [ ] `theme-color` meta tag makes the browser chrome match the hero (visible on Chrome for Android)
