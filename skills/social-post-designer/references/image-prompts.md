# Text-free image prompts (ChatGPT & Gemini)

One descriptive prompt, usable in both ChatGPT and Gemini. Results will
not be identical between tools — generate in both if possible, compare,
keep the better one. The image is the **visual-metaphor scene**: it must
tell the message by itself (one realistic or 3D focal subject, clear
action/situation, dramatic lighting and contrast). All text and the
logo are placed later in the layout (direct design and HTML preview) —
the headline is never part of the generated image.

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
[Metaphor subject + action/situation, described in detail], [setting],
[dramatic lighting], [mood/style: photorealistic or 3D render],
[composition: one focal point, subject position + reserved clean
negative space for the headline], [brand colour hints],
vertical 4:5 composition (1080x1350),
no text, no letters, no words, no numbers, no logo, no watermark.
```

Describe the metaphor, not a decoration: "a businessman in a suit
sitting trapped inside a black metal cage, gripping the bars, bright
office behind him" tells a story; "business icons on a light
background" does not and is below the bar.

## Example (bakery pitha, Instagram feed)

```
A young Bangladeshi child in a winter shawl cupping both hands around
a steaming pitha cake on a clay plate to warm them, cold blue winter
morning fog all around, one warm golden glow from the pitha lighting
the child's face, subject in the lower two-thirds of the frame, the
top third is clean soft fog with empty space reserved for headline
text, deep blue and warm amber colours, vertical 4:5 composition
(1080x1350), photorealistic, cinematic lighting, no text, no letters,
no words, no numbers, no logo, no watermark.
```

## Style notes

- **Photorealistic** for metaphor scenes with people, food, products,
  places — the default for scroll-stopping posts.
- **3D render** for character/product metaphor scenes and playful
  brands.
- **Flat illustration** only when the brand or user explicitly wants a
  quiet/illustrated style; it rarely stops the scroll on its own.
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
