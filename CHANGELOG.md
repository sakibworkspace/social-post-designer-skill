# Changelog

## v1.3.0 — 2026-12-09

- Added the three named design styles taught by Mi Sakib, in a new
  `references/design-styles.md`: **Cinematic Style** (one story
  scene, dark cinematic mood, serif headline), **Minimal Style**
  (one object, 60% negative space / 30% content / 10% object, one
  accent colour) and **Glassmorphism Style** (floating translucent
  glass cards with glowing borders on a deep dark background, one
  neon accent, services/steps/pricing/features/testimonial in small
  readable cards; best for technology, AI, services, courses and
  pricing; not for reflective personal posts).
- Named styles are honoured: if the user names a style, the 3
  concepts differ within that style; if the style fights the brief,
  the skill pushes back honestly, then follows the user's decision.
  Glassmorphism is information-led by nature, so the infographic
  weak-concept rejection does not apply when it is explicitly
  named — its own bar applies instead (one hierarchy, one accent,
  limited cards, readable text, real depth).
- Updated SKILL.md, PROMPT.md, README and evals (new
  Glassmorphism-named and style-fights-brief cases, 20 total).

## v1.2.2 — 2026-12-09

- Headline margin rule refined: the top margin and the left/right
  side margins must be **equal to each other** — the same measured
  gap in px on all three sides, not just separate minimums. The
  single margin is at least the larger of ~8% of canvas height and
  ~6% of canvas width, applied identically top, left and right
  (e.g. ≈108px on all three sides at 1080×1350). Updated
  SKILL.md, PROMPT.md, platform-sizes reference, README and evals.

## v1.2.1 — 2026-12-09

- Headline placement must be correct: safe margins on all sides
  (top margin at least ~8% of canvas height, equal side margins),
  headline centred in the reserved negative space, clear gap
  between headline/subline and the scene subject, nothing touching
  any edge. Placement is checked in the quality checklist; wrong
  placement means rework before delivering.
- Design size is based on the platform: confirm/declare the
  platform first, compose for its exact size/aspect from the start
  (FB/IG feed 1080×1350 4:5 default, square 1080×1080, story/reel
  1080×1920 9:16, LinkedIn 1200×1200 or 1200×627, YouTube
  thumbnail 1280×720) — never design generic and crop later. Size
  stated in the deliverables; direct design rendered at that aspect.
- Avoid direct human faces by default: silhouette, back view, or
  figure without a visible face preferred, unless the brief
  genuinely requires a face.
- Updated SKILL.md, PROMPT.md, platform-sizes reference, README and
  evals (new headline-placement, platform-size and face-avoidance
  cases, 18 total).

## v1.2.0 — 2026-12-09

- Raised the concept quality bar to scroll-stopping visual-metaphor
  advertising design: each of the 3 concepts must be a story scene
  that tells the message in one image (one realistic/3D focal
  subject, dramatic lighting/contrast, negative space reserved for
  the headline), with exact big, bold, few-word headline wording
  readable at thumbnail size. Concept format now: metaphor scene,
  exact headline + subline, layout hierarchy, why it stops the
  scroll, weakness.
- Weak concepts must be self-rejected and reworked before presenting:
  generic/faint icons, blueprint/infographic posters, text-heavy
  layouts, pretty pictures with no story, no headline space
  (unless the user explicitly asks for a quiet/information-led style).
- No placeholder text in the final direct design: "[logo here]" /
  "[offer/CTA here]" boxes are omitted (noted below the design);
  marked blank areas belong only in the editable HTML version.
- Image prompt must describe the metaphor scene in detail, text-free,
  headline space reserved; headline stays in the layout.
- Updated SKILL.md, PROMPT.md, README, image-prompts reference,
  CONTRIBUTING, bakery example (metaphor concepts; flat-lay rejected)
  and evals (new weak-concept and placeholder cases, 15 total).

## v1.1.0 — 2026-12-09

- After concept choice, deliver BOTH versions: (1) direct rendered
  design the user can see immediately, no code shown, text placed in
  the layout so Bengali stays correct; (2) the same design as an
  HTML preview file for editing/revision. Then text-free image prompt
  + hex colours/font names.
- If an AI surface cannot render a design, the skill must say so
  honestly and give HTML + prompt instead — never pretend.
- Updated SKILL.md, PROMPT.md, README, CONTRIBUTING, bakery example
  and evals (new both-versions case) to match.

## v1.0.0 — 2026-12-09

Initial release.

- `social-post-designer` skill: brief → 3 distinct concepts → stop for
  choice → HTML preview layout + hex colours/font names + text-free
  image prompt (ChatGPT & Gemini).
- Core rule: serve the purpose, not the user's feelings — honest
  pushback on weak briefs/concepts, no inflated quality.
- Hard rules: text-free generated images with reserved headline space,
  marked blank logo area (never a fake logo), never invent
  prices/offers/statistics, never copy another brand, never publish,
  one format per request.
- References: platform sizes & safe margins, Bengali/other-script
  typography (conjuncts, line spacing), text-free prompt structure.
- Standalone HTML preview template (1080×1350 default).
- `PROMPT.md` paste-in version for ChatGPT, Gemini, Claude.
- Worked example (bakery winter pitha) and eval set with rubric.
