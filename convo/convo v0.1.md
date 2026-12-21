# Convo v0.1: Exponents restructure (2026-12-21)

## Decided by the agent (2.0.0)
- Start screen is `index.html`. Exponent field moved to `powers.html` so the start screen is
  the first thing a child sees. Reason: a start screen cannot share the screen with a 58 %-high field.
- Three choices on the start screen, not five, because three fit a phone without scrolling.
- One ⚙ drawer per page, from the shared kit. Page switches moved into the drawer; the header
  gear on the powers page and the fixed gear on the number line were removed.
- Drawer is light over the dark pages, so the kit's white buttons stay readable.
- Version log: 2.0.0 for this restructure; 1.0 for PRs 1 to 10, because no version numbers existed before.
- Research in `research/`, based on three standard web searches. Sources are search summaries, not
  full reads, and each file says so.
- Deep links from the old exponent page (`index.html?base=…&exp=…`) now point to `powers.html`.
  Links that still say `index.html?…` open the start screen instead of the field (see question 2).

## Questions for the owner (please answer)
1. Are the three start choices right ("Grow a power", "Tower numbers", "The number line"),
   or should "small numbers" get its own button?
2. Old links and bookmarks to `index.html?base=…&exp=…` now open the start screen. Should the start
   screen forward those to `powers.html` automatically?
3. Is the child's age about 9 to 12 right, and is the plain-words style right for them?
4. The drawer is light on dark pages. Keep it light, or make it dark to match the pages?
5. Is the page name "Tower numbers" right for the up-arrow page, or do you want "Up-arrows"?
