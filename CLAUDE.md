# Exponents: Claude Code pointer

Purpose: a small visual site for a child (about 9 to 12) to feel how large numbers grow. Powers
(repeated multiplication), tower numbers (Knuth up-arrows), and a number line that walks from one
to giant numbers and down to tiny ones. An adult helps the child choose.

Track: the big-numbers series (house style shared with the other repos of this owner).

- Design: `schematic.md` (v2.0.0, restructured 2026-12-21)
- Open work: `TODO.md` (each idea links to its research file)
- Research: `research/README.md` (index; the files are search-based leads, see each one)
- Q&A record: `convo/` (current: `convo/convo v0.1.md`). Never compact an old convo; start a new version.
- Previous site: `Archive/V1/` (copied, not moved; do not edit it)
- Shared settings drawer: `js/kit.js` and `css/kit.css` (copied from the shared kit; edit the originals, then re-copy)

How to run: open `index.html` in a browser (no server, no build). The pages load React and Babel
from a CDN, so an internet connection is needed. The logic tests live in the Exponents page scripts;
there is no test folder yet.

Rules:
- No student or child data is stored or uploaded. The only saved data is the child's or adult's own notes
  and the even-spacing choice, both in this browser only.
- Anything that is a teaching model rather than a fact must be labelled as one in the UI and docs.
- Facts in the number line cards come from the Googology Wiki and the sources on each card. Check
  before writing a number, and recompute what can be computed.
- Child-facing text: short sentences, plain words.
