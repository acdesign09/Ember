# Ember website: project rules

Ember is a weekly letter that recognizes the effort in someone's job search. This repo is the landing page ("Ember's Porch") plus a sample letter. Alex, the owner, is a UX designer and not a coder: do the code, git and deploy work yourself, explain changes in plain English, and finish by giving a direct Vercel preview link.

## Hard rules
- **Never read, print or dump `reference/background2.svg`.** It is about 7 MB (21,000 paths). Treat it as an image. If you need facts, use a script that prints only counts or the viewBox (5734 x 3200).
- **Never change the flame character's position or size.** The `.ember-slot` percentages (left, top, width, height) are tuned to the artwork. Add new layers inside the slot using percentages; don't move the slot.
- **Never simplify or re-trace the artwork** to fix a rendering problem. Detail is the point.
- Make one focused change at a time and verify it before the next.

## How the page is built
- Everything is in `index.html` (CSS, markup and a small script). No build step.
- Artwork: `reference/background2.svg` (porch), `reference/flame guy.svg` (character), `reference/background.png` (original PNG, reference only).
- `.porch-backdrop` keeps the artwork at a 1000:563 proportion on desktop; the flame's percentages are relative to it. On phones (`max-width: 900px`) the porch becomes a scene at the top (same 1000:563 proportion, slid sideways to centre Ember) with the intro card below it, so the same `.ember-slot` percentages apply on every screen size.
- On desktop the backdrop is framed, not centred: `left` slides it only as far as needed to keep the letter (50.3%) and its "Click to read" bubble clear of the intro card (660px reserve; the card column is `min(400px, 36vw)`), and `top` frames ultra-wide screens slightly below centre so Ember's feet and the floor stay in view. Checked at 940, 1024, 1200, 1280, 1440, 1600, 1920 and 2560 wide. Ember's percentages inside the backdrop are unchanged.
- Glow layers (`.flame-glow`, `.flame-aura`, `.letter-glow`) sit on top of the art with `mix-blend-mode: screen`. They respect `prefers-reduced-motion`.
- Environment light: `.lit-areas` is a second copy of the porch art with darks pushed to black (CSS filter), screened over the art and clipped to exclude the sky, so only the painted lit shapes (doorway, window, floor patches) brighten. `.firelight` is Ember's light on the cabin (overlay blend, centred on Ember's head at 45.3%, 53.9%). A small "Living light" script flickers both with layered random noise; nothing runs under reduced motion. Don't go back to drawn oval glows for lit areas: Alex found them unrealistic. Positions measured on a 1600x900 headless render of the SVG (not the PNG, whose layout differs).
- Floor light (`.floor-light` + blurred `.floor-bloom`): art copies masked (soft gradient mask, not clip-path, to avoid hard lines) to the porch floor where the door and window throw lantern light. Warmed with sepia and low saturation; high contrast alone turns them harsh red. The script flickers them with the lantern, adds occasional draft dips and drifts the bloom a few pixels.
- Night shade (`.night-shade`, multiply blend): darkens the whole scene to a cool night except pools of light around Ember, the lantern/doorway and the window patches on the floor. This contrast is what makes the light sources read; Alex wants everything near a light visibly affected by it. The "Living light" script lowers its opacity when the flame flares.
- Trees (`.tree-sway`): the trees are baked into the background, so each sway layer is a copy of the art clipped to one tree plus a margin of plain sky, skewed from its base on the rail (54.3%). The copy's sky hides the painted tree underneath, so no doubled edge; keep that sky margin wider than the sway and free of stars. For real tree motion, Alex can export the trees as a separate layer.
- Night sky (`.night-sky`): one `.star` per painted star, each placed with `--x`/`--y` percentages and its own twinkle timing, plus a `.shooting-star` every 22s.

## Lessons already learned
- The faint outlines on the porch art were anti-aliasing seams between touching shapes, not strokes. Each path now carries a thin stroke in its own fill colour to overlap neighbours. If the art is ever re-exported from Affinity or Recraft, re-apply that step or the outlines will return. (A blur, a PNG swap and re-tracing were not fixes.)
- The SVG is 5734:3200 (about 1.792) while the CSS assumes 1000:563 (about 1.776), so the art is stretched about 1%. Known and left alone because the flame's position depends on it.
- Preview deployments sit behind Vercel sign-in, so automated tools can't open them. Check changes with a local render (Chrome headless on the file) and then hand Alex the preview link.

## Known open issues
- None recorded. (Phone layout fixed: card now sits below the scene.)

## Branches and deploys
- Vercel project `ember-preview` builds every branch. Preview URL pattern: `https://ember-preview-git-<branch-with-slashes-as-dashes>-cwalexchen-9580.vercel.app`
- Main working branch: `work/ember-experience-rebuild`.
