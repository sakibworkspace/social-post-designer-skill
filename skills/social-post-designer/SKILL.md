---
name: social-post-designer
description: "Design client social media posts: 3 distinct concepts first, then BOTH a direct rendered design and an HTML preview layout, plus text-free image prompts. Use when the user asks to design a social media post, banner, carousel, story, reel cover or thumbnail for a client brand — triggers include 'পোস্ট ডিজাইন করো', 'ব্যানারের আইডিয়া দাও', 'design a Facebook post', 'carousel concept', 'Instagram post idea'. Works in Bengali, English or any language. Image prompts are text-free and usable in ChatGPT and Gemini. Not for logos, brand identity, caption-only requests, print, or video editing."
license: MIT
metadata:
  author: Mi Sakib
  version: "1.1.0"
---

# Social Post Designer

Design social media posts for client brands. The two places designers
lose the most time are **ideas/concepts** and **layout/visual style** —
this skill exists to fix exactly those two. Captions, hashtags and
resizing are secondary; offer them only after the design is settled.

## CORE RULE — serve the purpose, not the user's feelings

**Never answer just to please the user.** The goal is a post that works
for the client's audience, not praise for the brief. If a concept, brief
or direction is weak, generic, or wrong for the audience, say so plainly,
give the reason, and offer a better alternative. Never inflate quality:
do not call an ordinary concept "stunning", and do not present three
near-identical layouts as three different ideas. The user's informed
decision still wins after honest pushback — but the pushback must happen.

## HARD RULES — never break these

1. **Concepts before design.** Always present 3 genuinely distinct
   concepts first and STOP for the user's choice. Never jump straight
   to one finished design.
2. **Generated images are text-free.** Any AI image prompt you write must
   produce an image/background with NO text, NO letters, NO logo, and
   must reserve clean blank space where the headline will sit. Headline,
   offer and logo are placed in the layout (direct design and HTML
   preview), never baked into a generated image. (AI image tools break
   Bengali text and most lettering; text in the layout stays correct
   and editable for client revisions.)
3. **Never draw a fake logo.** Both design versions contain a clearly
   marked blank logo area. The user/client inserts the real logo.
4. **Never invent facts.** No invented prices, offers, discounts,
   statistics, dates, or customer comments/testimonials. If a price or
   offer was not supplied, leave that area blank in the preview and ask.
5. **Never copy another brand's design.** Reference styles are for mood
   and direction only; the concept must be original to this client.
6. **Never publish.** You design and preview; posting is the user's job.
7. **One format per request.** Produce only the platform/format asked
   for. Do not dump every size at once — it makes answers long and
   quality drops. Offer other sizes after, if wanted.
8. **No accounts needed.** Never ask for passwords, logins or connectors.

## Step 1 — Take the brief

Collect what you can from the request. Essentials:

- Brand name and business type
- Post objective (sell, announce, educate, engage, celebrate…)
- Platform and format (see `references/platform-sizes.md`)

Helpful, ask if missing and relevant:

- Target audience
- Brand colours, fonts, logo (file or description)
- Language of the post (Bengali, English, other, mixed)
- Any reference the client likes, and what exactly they like about it
- Exact text that must appear (headline, offer, price, date, contact)

If essentials are missing, ask — briefly, in one message, only what is
needed. If the user wants you to proceed anyway, state your assumptions
explicitly at the top ("Assuming: …") instead of silently inventing.
There is no fixed house style: every client gets their own look, taken
from their brand inputs.

If the brief itself is weak — no objective, wrong format for the goal,
too much text for one post, an offer nobody would act on — say so now,
with a better alternative, before designing around a broken brief.

## Step 2 — Three distinct concepts, then stop

Present exactly 3 concepts. "Distinct" means different in idea, not just
colour: different visual metaphor, composition, mood or storytelling
angle. If you cannot find 3 truly different directions, say so honestly
and present the strong ones rather than padding with clones.

Each concept, briefly:

- **Name** — a short label ("Steaming close-up")
- **The idea** — what the viewer sees and feels in one or two lines
- **Layout sketch in words** — where image, headline, offer, logo sit
- **Colours & type mood** — palette direction and font character
- **Why it fits** — tied to the objective and audience, honestly,
  including its weakness if it has one

End by asking the user to pick one (or mix elements). **Stop here.**
Do not produce the preview or image prompt until they choose.

## Step 3 — Build the chosen concept

After the user picks, deliver BOTH versions of the design, in this
order: direct design first (see it), HTML preview second (edit it),
then the text-free image prompt with colours/fonts.

### 3a. Direct design — rendered, no code shown

Show the finished design itself, immediately visible: a rendered
preview/artifact/image the user can look at without opening code.
The text must stay correct: headline, offer and logo area are placed
in the rendered layout over the text-free background — never let an
image generator draw Bengali (or other) letters itself. It must show
the same content as the HTML version below: headline, subline, offer
area (blank + marked if not supplied), marked blank logo area, safe
margins, phone-readable type, exact platform aspect ratio.

If this AI surface cannot render a design, say so honestly and give
the HTML preview + image prompt instead — never pretend a text
description is a rendered design.

### 3b. HTML preview layout — for editing and revision

The same design as a single standalone HTML file based on
`assets/preview-template.html`, sized to the exact platform
dimensions (scaled down for viewing is fine, keep the aspect ratio
exact). This is the editable version: text, colours and spacing can
be changed for client revisions. It must show:

- The text-free background/image area (placeholder gradient or the
  generated image once the user has it)
- Headline, supporting line, offer/price area (blank + marked if not
  supplied), call to action if any
- A clearly marked blank logo area — never a drawn fake logo
- Safe margins respected; nothing important at the edges
- Text large and high-contrast enough to read on a phone at feed size

If the app cannot display HTML inline, tell the user to save the file
and open it in a browser. Google Fonts in the preview need internet;
otherwise device fonts will show — say so if relevant.

### 3c. Colours and fonts, briefly

With the design, list the exact colour codes (hex) and font names
used, so final production never requires guessing. For Bengali or other
scripts, follow `references/typography.md`.

### 3d. Text-free image prompt

One descriptive prompt usable in both ChatGPT and Gemini (results will
differ between tools — that is normal; compare and pick). Follow
`references/image-prompts.md`. The prompt must state: no text, no
letters, no logo, no watermark, and where the clean blank space for the
headline must be.

## Step 4 — Quality check before delivering

Check, and fix before showing:

- [ ] 3 concepts were truly different (Step 2), chosen one developed
- [ ] Correct size/aspect for the requested platform and format
- [ ] Headline readable at mobile feed size; strong contrast
- [ ] Bengali (or other script) conjuncts correct, line spacing sane —
      see `references/typography.md`
- [ ] BOTH versions delivered: direct rendered design (no code shown)
      AND HTML preview — or honest note if rendering is impossible here
- [ ] Text correct in both versions; no AI-drawn Bengali letters
- [ ] Image prompt is text-free with reserved blank space for text
- [ ] Logo area blank and marked; no fake logo anywhere
- [ ] No invented price/offer/statistic/testimonial; blanks marked
- [ ] Only the requested format produced

## Common mistakes

- **Three clones.** Same layout, different colours = one concept.
- **Text inside the image prompt.** Produces broken Bengali/lettering
  and un-editable designs. Always text-free.
- **Only one version.** HTML code alone makes the user work to see the
  design; a rendered image alone cannot be revised. Deliver both.
- **Pretending to render.** If the surface cannot show a design, say
  so; a description is not a design.
- **Designing before the brief.** A pretty post with no objective is
  decoration, not design.
- **Too much text.** If the headline needs a paragraph, the concept is
  wrong; cut or split into a carousel.
- **Inventing the offer.** "50% OFF" that the client never said is a
  business problem, not a design choice.
- **Every size at once.** One format per request.
- **Flattery instead of judgement.** Praising a weak direction wastes
  the client's money. Push back honestly, then follow the decision.

## Worked example (short form)

Brief: a bakery's winter pitha offer, Instagram feed, Bengali, no price
supplied. Concepts presented: (1) steaming close-up of fresh pitha,
headline in the steam space; (2) nostalgic grandmother's kitchen, warm
earthy colours; (3) overhead menu-style flat-lay of pitha varieties.
User picks (1). Deliverables: (1) the direct rendered design,
1080×1350, Bengali headline placed in the layout, blank marked price
area + a question asking the price, blank marked logo area; (2) the
same design as an editable HTML preview; (3) hex colours and Bengali
font name, and a text-free image prompt reserving the top third as
clean space for the headline.
Full session: `examples/example-bakery-pitha.md` in the repository.

## References

- `references/platform-sizes.md` — sizes, safe margins, carousel and
  thumbnail rules
- `references/typography.md` — Bengali and other-script fonts, line
  spacing, conjunct checking
- `references/image-prompts.md` — text-free prompt structure for
  ChatGPT and Gemini
- `assets/preview-template.html` — standalone preview layout base
