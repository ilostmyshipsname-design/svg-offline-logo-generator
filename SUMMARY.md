# SUMMING UP — the SVG logo app, everything so far

This document is for an AI catching up. It sums up the whole collaboration between the owner
(a non-coder, mobile-only founder of an 11-month-old heritage & culture company) and the coder
AIs, from when the owner first said "let's talk" up to today.

---

## 1. THE APP ITSELF

- A **personal, 100% offline, single-file HTML** app for designing SVG logos, vector art,
  presentation graphics and app icons. No accounts, no cloud, no trackers, no dependencies.
- Runs on an **11-inch Android tablet**, touch + stylus. The owner has no computer — mobile only.
- The app is **index.html** in the repo `ilostmyshipsname-design/svg-offline-logo-generator`,
  served by GitHub Pages. It is **built and working**: full-screen layout, a square drawing
  paper with a step grid and safe margin, pinch zoom, save/load on the device.
- **index.html has NOT been touched** while all the design exploration below happened.
  Nothing goes into it without the owner's explicit go-ahead.
- Multiple AIs work in parallel. The repo's **HANDOFF.md is the source of truth** — a single
  running record (one giant line) of every page, decision and law.

## 2. HOW THE OWNER WORKS (every AI must know this)

- **Plain English only. No jargon.** If a word isn't everyday, it's wrong.
- **Always include the live page link** with every delivery. Never make the owner ask.
- **DO NOT RUSH.** Bugs that appear weeks later come from rushing now.
- The owner calls out mistakes bluntly ("are you daft"). The answer is to fix, not to explain.
- When the owner asks "why is X there", the answer is usually to **remove X**, not defend it.
- **Port working code verbatim** between pages; don't rebuild what already works.
- **One page at a time.** No extra pages, indexes or files the owner never asked for.
- The owner's design answers keep arriving as **real-world objects**: a photo of stacking pots,
  a hand sketch of a column. Watch for those.
- Demo pages are scratchpads; the owner judges by using them on the tablet.

## 3. THE JOURNEY, STEP BY STEP

1. **The app itself** was built and approved (index.html, untouched since).
2. **The wheel**: a round menu wheel. Through testing it was sorted: it can **resize, move
   around the canvas, turn, and park half off the edge** (the small tab moves it). The owner's
   verdict: **"this is a yes for this coding we'll add later"** — approved as a mechanism,
   to be coded into the app later. But the owner also said the wheel as drawn was
   **"super ugly"** — the mechanism is approved, the face is not.
3. **The realisation chain, in the owner's words**: "i realised its not the wheel but the
   container and then from container to color effects and then to how to present the color
   effects." So: the wheel is a container; the container holds **colour effects**; the open
   question is **how to present them**.
4. **Containers were explored**: astrolabe, watch, geometric origami books, tins that unscrew,
   a cabinet of drawers, stacking pots (the owner's shopping photo — three-tier screw-top pots,
   colour-coded lids, carry handle), and the **column sketch** (a vertical line with the layers
   as branches off it).
5. **The colour effects**: not flat colour chips — **effects** (pencil, ink, watercolour, paint,
   marker, pastel, metallic, charcoal, spray, chalk), each effect wearable on every colour.
   The pattern-generating code for all ten effects on any colour is built, working, and ported
   verbatim page to page.
6. **The latest working idea** (the owner's own): tap the packed wheel → **the wheel tips onto
   its side** → lying on its side you see its **layers stacked along the axle** (the column
   sketch) → pull a layer out → the stack parts and the gap holds that layer's colour-effects.
   Built and live (wheel-on-side.html).
7. The owner has now **left the wheel to one side** ("since we are having trouble with the
   wheel, lets leave it for now") and is doing this catch-up.

## 4. THE LAWS (settled, in plain English — every AI obeys these)

- **WORD BAN**: never call the folded wheel "little sun". Plain names only (the wheel, the small
  wheel, the tab, the border, the marker).
- **NO FINGER STUFF**: no double-taps, no tap-counting, no hidden gestures. Taps act only on
  real, visible controls.
- **EFFECTS LAW**: "we aren't pinning colors we are pinning color effects" — every part carries
  a colour EFFECT, never a flat colour chip.
- **WHOLE-DEVICE LAW**: "use the entire device" — the screen itself is painted; no empty wells,
  no inset frames.
- **CONTAINER-IS-EMPTY-SPACE LAW**: the container is empty space, as layered as you want.
- **UNPACKING LAW**: unpacking happens only inside the container's menu, never on the drawing
  paper.
- **DOOR LAW / DOOR-ONLY LAW**: the packed wheel on the paper is the door — one tap in, one tap
  back. Once open, the wheel leaves the room; the user's action is never mirrored back at them.
- **MANY-CIRCLES LAW**: an opened container is a space of circles; never cram everything onto
  one circle's rim.
- **DEPTH LAW**: "there is too many colors and too many pen types... its a container containing
  layers and layers and layers... its like at home."
- **HANDS LAW**: "open the container taking stuff out via drop and drag and packing back via
  drop and drag" — unpacking is done BY HAND. Drag out, drag back. No button unpacks for you.
- **SPACE LAW**: the workspace holds exactly what you've taken out, where you dropped it.
- **EFFECTIVE-AND-EFFICIENT SPACE PRINCIPLE** — THE measure for every layout decision:
  effective = everything you need is reachable where you work; efficient = nothing crammed,
  nothing wasted.
- **DIGITAL SPACE LAW**: "dude you are in digital space, do you think you're going to run out of
  space" — space never runs out. Never design like a physical object with limited room. The only
  real limit is the person's thumb (one screen, one reach) — an ordering problem, not a space
  problem.
- **TURN LAW**: stacked containers are opened by TURNING (twist like a jar); an exploded view
  can show all layers at once.
- **LAYER LAW**: layers are organised by EFFECT, not colour — one layer = one effect worn by
  every colour (the pencil layer = "pencils of all kinds"). "We are not in the color menu here."
- **ANY-COLOUR LAW**: there is no fixed colour set. Effects paint on ANY colour. The person
  picks their own colours, any count.
- **PRESENCE LAW**: "as long as the color is there, the effect should be there" — a colour
  picked in the colour menu instantly exists on every layer. Nobody stocks layers; the colour
  menu is the only place colours are chosen.
- **WORDS LAW**: pages speak in PICTURES. Words only on real controls and as tap feedback. No
  explaining paragraphs, no hint texts painted on the canvas.
- **FURNITURE RULE**: physical forms (trays, cabinets, drawers, pots, tins) appear in the app
  ONLY if the owner explicitly chooses them. "You are in a digital space" overrides all
  furniture metaphors by default. When the owner asks "why is this a tray/cabinet", remove it.
- **ONE PAGE AT A TIME** (see section 2).

## 5. WHAT IS SETTLED vs WHAT IS OPEN

**Settled:**
- The app itself (index.html) — built, working, untouched.
- The wheel's MECHANISM (move, resize, turn, half-park) — approved, to be coded in later.
- The effect machinery — ten effects, any colour, working code, ported verbatim everywhere.
- The flow: the packed wheel on the paper is the door → the container opens → layers on top of
  layers → one layer = one effect on every chosen colour → hands drag effects out and back.
- The latest presentation: the wheel tips onto its side; its layers stand stacked on the axle;
  pull a plate, the gap holds that layer's colour-effects.

**Open:**
- **The wheel's FACE** — what the wheel/container actually LOOKS like. The owner is LEAVING the wheel
  for now and WILL COME BACK to it. It is parked, not abandoned — and not a problem to keep grinding at.
- The container's form: astrolabe, geometric origami, the pots, the column, or no furniture.
- Whether the app should even START with the wheel ("is it necessary to start with the wheel?" —
  unanswered; "we still don't know what the wheel looks like").
- Pulling a layer should be a DRAG (hands law), currently a tap in the demo.
- The colour menu where the person picks their own colours — not built yet.
- The pen menu (the ten pens) — separate menu, agreed, not built.
- Everything above waits to be brought INTO index.html with the owner's explicit go-ahead.

## 6. THE LIVING PAGES (all offline single-file HTML, served on GitHub Pages)

- index.html — THE APP (untouched)
- wheel-on-side.html — the wheel tips onto its side; layers stacked; pull one out  ← current
- one-layer.html — one layer alone: one effect on every colour (bare, no furniture)
- wheel-menu.html — tap the wheel → the menu room: colours and their effects
- jar-tower.html — the stacking pots as a tower; unscrew lids; exploded view
- container-upon-container.html — tins that unscrew; exploded view
- take-it-out.html — drag an effect out of a container onto the work, drag it back
- to-the-layers.html — the journey from the paper into the layers
- layers-and-layers.html — the cabinet of drawers
- opened-container.html — an opened container as a space of circles
- first-wheel.html — the colour effects wheel (ten effect wedges, colour petals)
- colour-wheel.html — the approved wheel mechanism (move, resize, turn, half-park, tab)
- studio-page.html — the owner's blocks page (the owner has used it)
- SUMMARY.md — this document

Deleted after the owner's "there is stuff here im not using at all": 23 old scratch pages plus
the map page. Their designs survive in HANDOFF.md and git history.

## 7. TECHNICAL NOTES FOR THE CODER

- Single-file HTML/CSS/JS; no build step; Android tablet; GitHub Pages ("Deploy from branch",
  main/root). Verify deploys with the Pages builds API; nudge with an empty commit if stuck.
- Effects are SVG `<pattern>`s generated per colour (pencil dashes, ink hatching, watercolour
  wash, paint blobs, marker strokes, pastel grain, metallic bands, charcoal blur, spray speckle,
  chalk strokes) — code ported VERBATIM between pages; never re-invented.
- Interaction idioms: single rAF "chase" loop (transform/points/opacity only); real-drag canvases
  get touch-action:none + preventDefault in pointerdown ONLY (pan-y everywhere else); 8px
  moved-threshold; elementFromPoint + closest('[data-name]'); every interactive element tagged
  with data-name/data-stroke/data-sw; per-card id PREFIXES (getElementById is document-wide —
  duplicate ids are a real bug class); a dragged element gets pointer-events:none so it never
  catches its own drop test.
- Standing checks before every commit: JS syntax check; stub-build test with a fake document
  (counts tagged parts, checks duplicate ids, checks defs, requestAnimationFrame stored not
  called).
- HANDOFF.md is one giant line (~118KB) — append with python `lines[72]+=text`, never rewrite.
- Commit messages short and plain. Never touch index.html without explicit go-ahead.

## 8. WHERE WE LEFT OFF (today)

The owner said the wheel is having trouble, is LEAVING it for now — meaning they WILL come
back to it later — and is taking this summary to another AI (Claude) so it can catch up.
IMPORTANT: the wheel is PARKED, not abandoned and not a wall to keep hitting. The next
conversation should NOT reopen the wheel unless the owner brings it back. Work on the other
open items in section 5 (the colour menu, the pen menu, drag instead of tap, and so on) until
the owner returns to the wheel.
