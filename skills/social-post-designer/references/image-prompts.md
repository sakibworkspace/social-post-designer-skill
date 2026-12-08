# Text-free image prompts (ChatGPT & Gemini)

One descriptive prompt, usable in both ChatGPT and Gemini. Results will
not be identical between tools — generate in both if possible, compare,
keep the better one. The image is a **background/visual only**: all text
and the logo are placed later in the layout (direct design and HTML preview).

## Non-negotiable prompt elements

Every prompt must explicitly include:

1. **No text**: "no text, no letters, no words, no numbers, no logo,
   no watermark, no signage with writing"
2. **Reserved blank space**: where the headline will sit, described as
   clean and uncluttered, e.g. "the top third is clean, softly lit
   empty space reserved for headline text"
3. **Aspect/size**: state the format, e.g. "vertical 4:5 composition
   (1080×1350)"
4. **Subject placement**: keep the subject out of the reserved space
   and out of the outer 6% margins

## Prompt structure

```
[Subject + action], [setting], [lighting], [mood/style],
[composition: subject position + reserved blank space position],
[brand colour hints], vertical 4:5 composition (1080x1350),
photorealistic / flat illustration / 3D render (pick one),
no text, no letters, no words, no numbers, no logo, no watermark.
```

## Example (bakery pitha, Instagram feed)

```
Close-up of freshly steamed Bangladeshi pitha cakes on a clay plate,
gentle steam rising, warm winter morning light from the left, cozy
rustic bakery mood, subject in the lower two-thirds of the frame, the
top third is clean soft warm-brown empty space reserved for headline
text, earthy brown and cream colours, vertical 4:5 composition
(1080x1350), photorealistic food photography, no text, no letters,
no words, no numbers, no logo, no watermark.
```

## Style notes

- **Photorealistic** for food, products, people, places.
- **Flat illustration** for education, finance, tech, kids, explainers.
- **3D render** for product hero shots and playful brands.
- Match the concept's mood; do not default everything to "photorealistic,
  vibrant, 8k" — generic prompts make generic posts. If the concept is
  weak, fix the concept, not the adjectives.
- Brand colours: name 1–2 colours maximum in the prompt; exact hex
  belongs in the layout, image tools only approximate colour.
- People: describe age range, clothing, expression and cultural context
  plainly; avoid asking for a real/celebrity likeness.

## If the generated image comes back wrong

- Text appeared anyway → regenerate with the no-text line repeated at
  the end; or crop/cover only if the layout genuinely allows it.
- Reserved space is busy → ask for "minimalist background, lots of
  negative space" and move the subject lower/higher explicitly.
- Wrong aspect → restate the aspect and dimensions; do not stretch.
- Still failing after 2–3 tries → tell the user honestly and offer a
  layout-led design (colour/pattern background) instead of burning
  more generations.
