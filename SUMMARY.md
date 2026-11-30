# SUMMING UP — the app

For Claude, to catch up. The running record lives in HANDOFF.md in this repo. Nothing new is coded without the owner's go-ahead.

**What it is.** An offline SVG logo and vector drawing app, to be a single HTML file for an 11-inch tablet with stylus and touch. No accounts, no cloud. **The app itself has not been built yet.** index.html (in this repo, served by GitHub Pages) is the MOCK UP only — made early, untouched since, with none of the decided work applied.

**Sections.** Home (project overview and saved works), Studio (the drawing canvas), Font Studio, Project Manager, and Import & Export. A 3D Spin section is planned last, inside this app. Image Studio was removed, and image editing will happen on the canvas.

**What works in the mock up (verified against this repo's index.html).**
- Drawing: pen or finger, with shape recognition for lines, circles, ovals, polygons and open strokes.
- Sides counter: changes the number of sides, accepts typed numbers up to 360, and goes back to the original drawing.
- Groups: several strokes held together, with one stroke editable inside; groups are permanent, and a Leave Group button replaces ungrouping.
- Controls: move, resize, rotate, flip on any axis, copy, delete and a 100-step undo.
- Zoom and layout: a fixed 1000 × 1000 artboard, pinch zoom, and icon-only bottom navigation.
- Saving: auto-save on the device (svglogo.v1), and the app reopens on the section you left.
- Undo and Redo buttons currently sit at the BOTTOM of the studio, with Whole Group, the sides counter and the flip axis.

**Decided (in the handoff — not all built yet).**
- Studio layout, no bars: top edge = Pen, Eraser, Layers, Undo, Redo, with Menu at the top right; left = Colour and Rub; right = Share; bottom = Save, Clear (it asks yes or no) and Tools, which opens upward. NOTE: the current build still has Undo and Redo at the bottom — the decided layout is not yet applied.
- Pen: a pen manager, with smoothing as a setting under each pen.
- Eraser: it scrapes away parts of strokes. It never deletes a whole shape.
- Pull points: dots on a dashed border, with a typed number for how many.
- Stamps and borders: tools, not drawings. They come from files you add or ones you draw yourself, with no preset gallery.
- Gestures: pinch means zoom only. There are no zoom buttons and no on-canvas buttons.
- Import & Export: a planned section, not working yet — import SVG, fonts and images; export SVG and finished logos; save a copy to the device; share a design.

**The colour effects chapter (settled).**
- Colour EFFECTS, not flat colour chips — the owner's words: "we aren't pinning colors we are pinning color effects".
- One layer = one effect worn by every colour the person chose ("pencils of all kinds... the pencil effect on a colour, as we are not in the color menu here").
- There is no fixed colour set — effects paint on ANY colour, any count ("what if a person picks a color not of the 20").
- "As long as the color is there, the effect should be there" — a colour chosen in the colour menu exists on every layer automatically. The colour menu is the only place colours are chosen.
- The demo pages use ten stand-in effects (pencil, ink, watercolour, paint, marker, pastel, metallic, charcoal, spray, chalk). That list is NOT a settled set — the real effect list is still to settle.

**Menus and hands (settled).**
- The tools menu opens as the accordion: rows with the title on the left and an arrow on the right, opening in place and pushing the rows below down. Many sections can stand open at once — opening one does not close the others.
- Menus are calm moments: you put the stylus down, browse, decide. Nothing is needed from a menu while drawing — the drawing path itself is instant.
- Two hands: pen and rub are floating buttons near the canvas, one per hand, both draggable, both remembered, far enough apart that a rushed finger never hits the wrong one. Colour's home is the left.

**Still to settle.**
- The real list of colour effects (the demo's ten are stand-ins).
- The popups: Tools, Layers and Colour. The tools accordion is settled (above); the Layers and Colour popups are not built yet.
- Side tabs on the screen edge: compared, not settled.
- The container's form: astrolabe, geometric origami, the stacking pots, the column sketch, or no furniture at all — none chosen.
- Pulling a layer should be a drag, not a tap (currently a tap in the demo).
- The colour menu and the pen menu: agreed as separate menus, not built yet.

**Planned, not built.** Layers, the eraser, mirror drawing, shape maths, Font Studio, Project Manager, Import & Export, and the 3D section.

**The wheel — the only agreement about it.** The working wheel (move, resize, turn, park half off) is a yes, to be coded into the app later. The owner is leaving the wheel for now and will come back to it.
