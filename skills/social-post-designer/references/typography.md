# Typography — Bengali and other scripts

Posts may be in Bengali, English, any other language, or mixed. The
headline lives in the layout — direct design and HTML preview (never inside a generated
image), so correct script rendering is your responsibility.

## Bengali

- Use a proper Bengali font with full conjunct (যুক্তাক্ষর) support.
  Reliable free choices (Google Fonts): **Hind Siliguri** (clean,
  modern), **Noto Serif Bengali** (editorial), **Baloo Da 2** (bold
  display), **Tiro Bangla** (classic serif). Pick by brand mood; name
  the exact font in the delivery notes.
- **Check conjuncts character by character** in the final headline:
  ক্ষ, জ্ঞ, ঞ্চ, ষ্ট, স্ত্র, দ্ধ, etc. must render as joined forms, not
  broken pieces. If you are unsure of a spelling, ask — do not guess
  a client's headline.
- Line height: Bengali needs more room than Latin — use
  `line-height: 1.35–1.5` for headlines, `1.6` for body text.
  Matra (headline stroke) and below-baseline signs must never clip.
- Avoid letter-spacing on Bengali: it breaks conjunct joining. Use
  weight and size for emphasis instead.
- Mixed Bengali + English/numbers: keep one visual size; Latin usually
  needs ~5–10% smaller size to match Bengali x-height feel. Test both
  lines together, not separately.
- Numerals: Bengali digits (০১২৩…) or Latin digits — match the brand's
  existing posts; never mix both in one design.

## Latin / English

- Display headline: a strong grotesque or serif by mood (e.g. Archivo,
  Playfair Display, Space Grotesk). Body: a neutral sans (Inter,
  Hind Siliguri also covers Latin well for mixed posts).
- Letter-spacing is fine for Latin uppercase labels; keep headlines in
  sentence or title case for readability.

## Other scripts (Arabic, Hindi/Devanagari, Urdu, etc.)

- Same rules as Bengali: script-appropriate font (Noto family covers
  most), generous line height, no letter-spacing on joining scripts
  (Arabic/Urdu), check joined forms, ask when unsure of spelling.
- Right-to-left scripts: set `dir="rtl"` on that text block in the
  preview and align layout accordingly.

## Universal rules

- Maximum **2 font families** per design (headline + body). One is
  often better.
- Headline must pass the mobile test: instantly readable at ~360px
  wide. Contrast ratio headline vs background at least 4.5:1.
- Never fake bold with text-shadow/stroke; use a real bold weight.
- Always report exact font names and hex colour codes with the preview
  so production needs no guessing.
