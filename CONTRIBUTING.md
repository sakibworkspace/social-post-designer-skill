# Contributing

Thanks for improving Social Post Designer.

## Non-negotiables

These rules are the point of the skill. Pull requests that weaken them
will not be merged:

1. **Concepts before design** — 3 genuinely distinct visual-metaphor
   concepts (story scene, exact bold headline, why it stops the
   scroll), then stop for the user's choice. Weak faint-icon /
   infographic / text-heavy concepts are self-rejected and reworked,
   never presented.
2. **Text-free generated images** — headline/offer/logo live in the
   layout; prompts reserve blank space and ban text/logos.
   **Both versions** — direct rendered design (no code shown) AND
   HTML preview for editing; if a surface cannot render, say so
   honestly, never pretend.
3. **Never invent facts** — no made-up prices, offers, statistics or
   testimonials; blanks stay blank and marked.
4. **No fake logos, no copied brand designs, no publishing.** No
   placeholder text ("[logo here]") in the final direct design.
5. **Anti-sycophancy** — serve the purpose, not the user's feelings;
   honest pushback with a better alternative.
6. **Portable** — must keep working in Claude, ChatGPT and Gemini;
   no single-AI-only features. `PROMPT.md` must stay in sync with
   `SKILL.md`.

## Good contributions

- New platform sizes/formats with sources
- Typography guidance for more scripts/languages
- Better concept-generation techniques (with an example session)
- Preview template improvements that stay standalone (single HTML file)
- New eval cases in `evals/evals.md`, especially failure cases

## Before submitting

- Run the eval prompts and note results in your PR.
- Check internal links still resolve.
- Open `assets/preview-template.html` in a browser and confirm it
  renders standalone.
- Update `CHANGELOG.md`.
