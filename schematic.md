# Exponents: schematic (v2.0.0, 2026-12-21)

## 1 Purpose and audience
- **Purpose:** help a child feel how fast numbers grow when they are multiplied again and again.
  Each page takes them one size further.
- **Child:** about 9 to 12. Reads short sentences. Can multiply by small numbers. May not yet know
  the small raised-number notation, so the page shows the repeated multiplication first.
- **Adult helper:** sits with the child at the start, chooses the first page, reads the settings
  drawer. Writes notes for improvement there.

## 2 How the site is visited

Arrival and main paths (text flow):

```
arrive (index.html, "Start here")
  │
  ├─ [Grow a power]  ──► powers.html   base 2..10, exponent slider, + / − , replay growth
  │                        │
  │                        └─ "see 10³ as a field of cells" links come IN here from the number line
  │
  ├─ [Tower numbers] ──► uparrow.html  base, arrows (power / tetration / pentation), n
  │                        │
  │                        └─ "see a^n as a field of cells" ──► powers.html?base=&exp=
  │
  └─ [The number line] ─► numberline.html  chapters, next number, play, drag the line
                           │
                           └─ landmark links ──► powers.html?base=10&exp=…

every page:  ⌂ Start (top) · page tabs (top) · ⚙ settings (bottom right, always)
return:      ⌂ Start on any page, or the browser back button; nothing else is needed.
```

How a child moves between pages:
1. Tap a page tab, or the ‹ › edge arrows on wide screens, or a link inside the page.
2. Each page keeps its own place in the address (e.g. `?base=2&exp=3`, `#googol`), so a reload or
   a return visit lands in the same spot.
3. Nothing is saved between visits except notes and the even-spacing choice (this browser only).

## 3 Strategy for helping the child explore

The ladder, used on every page:

1. **Look.** The first thing on screen is one picture: a seed cell, one bar, one number.
2. **Try.** One big control (+ / −, next, a tab). Every press changes the picture a little.
3. **Check.** The maths line under the picture says what happened in words and symbols
   (e.g. 2³ = 8). The adult can point at it.
4. **Explore.** Other bases, other arrows, the other pages. Links say where they go.
5. **Remember.** A short line of "how it is defined" and "to get a feel for it" on the number line.
   Notes let the adult record what the child asked.

Rules of the strategy:
- **Hints come only on request.** Captions describe what is happening; they do not quiz.
  Any help text sits in the settings drawer or behind a "?" the child chooses to open.
- **What the child sees first:** the start screen with three choices and one plain sentence each.
  Not the settings, not the notes, not the sources.
- **Progress without pressure:** no score, no timer, no streak. The page shows where you are
  ("exponent 3", "1 of 76") and that is all. Going back is always free.
- **Explain once, then trust the picture.** Long definitions stay in the card, not in the way.

## 4 Pages and what each does

| Page | File | What the child does | Notes |
|---|---|---|---|
| Start | `index.html` | Picks one of three large choices | No maths here; plain Kit drawer |
| Grow a power | `powers.html` (was the exponent field) | Slides the exponent, watches the field grow; base 2 to 10 | Settings: display switches and speed |
| Tower numbers | `uparrow.html` | Chooses base and arrows; steps n; sees the tower and "how big is that?" | No switches yet; drawer says so |
| The number line | `numberline.html` | Walks chapters, next number, play; drags the line | Settings: even spacing, hidden regional names, small numbers |

Shared on every page: ⌂ Start link, page tabs, the ⚙ drawer (section 5).

## 5 Settings (the ⚙️ drawer)

One button per page, bottom right, always visible. Its drawer has, in order:
1. **About this version:** site name, version 2.0.0, date.
2. **Page settings:** added by each page with `Kit.addSection` (the page's own switches).
3. **Notes for improvement:** write a note, it is tagged with the page and the topic the child was on;
   mark done, reopen, delete; copy all notes as text. Stored on this device only.
4. **Version log:** newest first. 2.0.0 (this restructure) and 1.0 (PRs 1 to 10, before version numbers).

The drawer is a light panel over the dark pages, slightly see-through so the page shows behind it.

## 6 Files

- `index.html`: start screen. `powers.html`: exponent field. `uparrow.html`: tower numbers.
  `numberline.html`: number line.
- `js/kit.js`, `css/kit.css`: shared settings drawer (copied from the shared kit).
- `CLAUDE.md`, `schematic.md`, `TODO.md`, `LESSONS.md`: project notes.
- `research/`: research index and one file per question.
- `convo/`: Q&A record.
- `Archive/V1/`: the site as it was before 2.0.0 (index, numberline, uparrow, LESSONS, TODO).

## 7 Status log

- **2026-12-21:** Restructured to the house style. Previous site archived as `Archive/V1/`.
  New start screen. Exponent field moved to `powers.html`. Settings drawer on every page
  (Kit), version log from 1.0 to 2.0.0. Research files added. Open questions in `convo/convo v0.1.md`.
  Checked in headless Chromium at 1024×768 and 390×844: no console or page errors, no horizontal
  scroll, drawer opens, a note saves and lists, log shows 2.0.0. The CDN was blocked in the build
  session, so the test served React and Babel from npm copies. Not yet checked on a real tablet.
