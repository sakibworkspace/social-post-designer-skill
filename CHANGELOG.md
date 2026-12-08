# Changelog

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
