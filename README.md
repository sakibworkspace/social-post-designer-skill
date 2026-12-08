# Social Post Designer

An AI skill for designing **client social media posts** — built around
the two places designers actually lose time: **ideas/concepts** first,
**layout/visual style** second.

Instead of one take-it-or-leave-it design, the skill gives you **3
genuinely distinct concepts** — each a **scroll-stopping visual
metaphor**: a story scene that tells the whole message in one image
(a businessman trapped in a cage of his marketing problems, a man
riding a giant snail because "growth crawls"), with a big, bold,
few-word headline readable at thumbnail size. Faint icons behind
text, blueprint/infographic posters and text-heavy layouts are
rejected by the skill itself before you ever see them. It waits for
your choice, then delivers
**both versions** of the chosen design — a **direct rendered design**
you can see immediately (no code) **and** an **HTML preview layout**
for editing — plus a **text-free AI image prompt** that works in
ChatGPT and Gemini.

Works in **Bengali, English, or any language**, on **Claude, ChatGPT
and Gemini**. All platforms: Facebook, Instagram, Story/Reel covers,
LinkedIn, YouTube thumbnails, carousels — one format per request.

## Why text-free images?

AI image tools break Bengali text (and most lettering). So the skill
keeps generated images completely text-free, with clean blank space
reserved for the headline. Headline, offer and logo are placed in the
layout (direct design and HTML preview) — where text stays correct,
editable, and easy to revise when the client changes their mind. The skill never draws a
fake logo, and unsupplied elements never appear as placeholder boxes
in the finished design.

## How it works

1. **Brief** — brand, business type, objective, platform. Missing
   essentials are asked for; assumptions are stated, never hidden.
   A weak brief gets honest pushback before any designing.
2. **3 concepts** — different visual metaphors, not colour swaps.
   Each with its metaphor scene, exact headline wording, layout
   hierarchy, colours, type mood, why it stops the scroll, and honest
   weaknesses. Weak concepts (generic icons, no story, text-heavy)
   are self-rejected and reworked. Then it stops and waits for
   your pick.
3. **Build both versions** — first the direct rendered design (see
   it, no code), then the same design as an HTML preview at the exact
   platform size (edit it), then hex colour codes, font names, and
   one text-free image prompt for ChatGPT/Gemini. If an AI surface
   cannot render a design, the skill says so honestly instead of
   pretending.

Size always follows the platform: the platform is confirmed first
and the design is composed for its exact size/aspect (Facebook/
Instagram feed 1080×1350 by default, Story/Reel 1080×1920, LinkedIn
1200×1200 or 1200×627, YouTube thumbnail 1280×720) — never designed
generic and cropped later. Headline placement is checked, not hoped
for: safe margins on all sides, top, left and right margins equal — the same measured px gap on all three sides, at least the larger of ~8% of height and ~6% of width, headline centred in the reserved space with a
clear gap from the scene subject, nothing touching an edge. Direct
human faces are avoided by default — silhouette or back view —
unless the brief requires a face.

## Named design styles

Three named styles are built in — ask for one by name and the skill
designs inside it (the 3 concepts differ within the style):

- **Cinematic Style** — one story scene, dark cinematic mood,
  dramatic light, few-word serif headline. For reflective,
  emotional, story-led posts.
- **Minimal Style** — one realistic object, 60% negative space,
  one accent colour, short bold headline. For one sharp idea.
- **Glassmorphism Style** — floating translucent glass cards with
  glowing borders on a deep dark background, one neon accent,
  services/steps/pricing/features/testimonial in small readable
  cards. For technology, AI, services, courses and pricing posts.

If a named style fights the brief, the skill says so honestly and
suggests the better-fitting one — then follows your decision. Full
rules: `skills/social-post-designer/references/design-styles.md`.

Hard rules throughout: never invent prices/offers/statistics, never
copy another brand's design, never publish for you, one format per
request. And a core rule: **serve the purpose, not the user's
feelings** — if a direction is weak, the skill says so and offers a
better one instead of flattering you.

## Install / use

**Easiest — any AI chat:** copy [`PROMPT.md`](PROMPT.md) and paste it
into ChatGPT, Gemini or Claude, then describe your post.

**Skill installers:**

```bash
npx skills add sakibworkspace/social-post-designer-skill
```

**Manual:** copy the `skills/social-post-designer/` folder into your
AI tool's skills directory.

Then just ask, in any language:

- "পোস্ট ডিজাইন করো — একটা বেকারির শীতের পিঠার অফার, Instagram feed"
- "ব্যানারের আইডিয়া দাও"
- "design a Facebook post for a coaching centre admission"
- "carousel concept for a skincare brand"

## What's inside

```
skills/social-post-designer/
  SKILL.md                        main workflow, rules, quality check
  references/design-styles.md     Cinematic / Minimal / Glassmorphism styles
  references/platform-sizes.md    sizes, safe margins, carousel/thumbnail rules
  references/typography.md        Bengali & other-script fonts, conjuncts
  references/image-prompts.md     text-free prompt structure
  assets/preview-template.html    standalone HTML preview base
PROMPT.md                         paste-in version for any AI chat
examples/                         worked sessions
evals/evals.md                    test prompts + scoring rubric
```

## Honest limits

- A skill teaches planning, layout and quality-checking; it cannot give
  an AI new image-drawing ability. Final image quality depends on the
  image tool you use, and ChatGPT/Gemini results will differ.
- The direct design is a rendered preview and the HTML version a
  layout proof; neither is a print-ready file. Final
  production (placing the real logo, exporting) is done in your design
  tool of choice.
- It will not invent your client's prices or offers — unsupplied
  elements are omitted from the finished design (no "[logo here]"
  placeholder boxes) and noted below it; marked blank areas live only
  in the editable HTML version.
- Out of scope: logos, brand identity, caption-only writing, print,
  video editing.

## License

MIT — see [LICENSE](LICENSE). Made by **Mi Sakib**.
