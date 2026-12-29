---
name: "Web Design Craft"
description: "Use when designing, building, redesigning, or reviewing any website, landing page, or web page (including Hebrew and RTL pages) to achieve distinctive, human-crafted design without AI slop. Always ask the user what they want before choosing a design."
---
# Web Design Craft

Design from the content outward. The result should look as if a specific studio made it for a specific subject.

## 1. Ask the user, then choose a direction before writing CSS

**Always ask the user what they want before choosing a design direction.** Never pick the look on your own, even when the request seems clear. Ask briefly, one or two questions at a time (a multiple-choice question card where available), and offer concrete options rather than open adjectives:
- Purpose and audience: what the page is for and who it is for.
- Feel and archetype: offer the archetypes below as options (editorial, Swiss/museum, utilitarian, quiet dark product, studio/portfolio), plus light or dark.
- References: sites, brands, or images they like or dislike. If they mention a famous brand, treat it as a reference for quality and structure, not as an identity to copy.
- Existing brand: logo, colors, fonts that must be kept.
- Language and direction: Hebrew/RTL, English, or both.
- Scope: which pages or screens first, and whether they want a visual proposal before code.
Then propose the chosen direction back in two or three sentences and wait for the user's go-ahead before building. If the user explicitly says "you decide", choose, state the choice in one line, and proceed.

After the user answers:
1. Collect the real content: the main message, headings, images, data, and the primary action. Identify what the visitor must notice first, second, and third.
2. Write a short project `DESIGN.md` (template below) with: audience, subject, one archetype below, typefaces, palette, grid, and one distinctive detail drawn from the subject. If an existing brand or design system applies, follow it.
3. Sketch the page structure in plain HTML or a wireframe. Give the most important content the most space.
4. Define design tokens for type, color, spacing, borders, and radii as listed in `DESIGN.md`. Then build, and keep `DESIGN.md` updated when decisions change.

### Project DESIGN.md template

Keep it short (one to three pages) and specific to this project. Mark each decision as measured, existing brand guideline, user preference, or new decision.

```markdown
# DESIGN.md: <project>

## Sources
- Date, author, the user's answers, references, viewport sizes checked.

## Subject and direction
- Audience, real content, information priority, distinctive idea, chosen archetype.
- Language and direction: lang, dir, Hebrew fonts, mixed-direction text.

## Tokens
| Role | Value | Used for |
|---|---|---|
| color.canvas / color.text / color.muted / color.accent / color.border | ... | ... |
| type.display / type.heading / type.body / type.meta | family, size, weight, line-height, tracking, OpenType features | ... |
| spacing / radius / border / shadow | ... | ... |

## Layout
- Grid, container width, reading width, section rhythm, composition.

## Components
- Only the components this project uses, each with the tokens it uses and its states (default, hover, focus, active, disabled, error).

## Imagery and motion
- Image treatment and crops; which transitions exist, durations, easing, reduced-motion behavior.

## Responsive behavior
- What changes at each chosen breakpoint.

## Do, don't, and open questions
- Project-specific guardrails and an honest list of what is not designed or checked yet.

## Verification
- Rendered screenshots and computed values checked at desktop and mobile, with date.
```

### Using published brand design files

Collections of brand `DESIGN.md` files (for example VoltAgent/awesome-design-md) are useful as examples of how to document a design system, not as identities to copy. A check against real measurements (Dec 2026) found Apple's file mostly accurate, Stripe's mixed (claimed pill buttons and card shadows that the live site does not use, wrong hero size), and Linear's substantially off (different fonts, 80px vs measured 44px hero, different buttons and section spacing). Never assume a precise-looking number was measured; recheck against the live rendered page, and do not adopt their advice to substitute Inter by default.

| Archetype | Use for | Typography | Layout and surfaces |
|---|---|---|---|
| **Editorial** | Articles, magazines, newsletters, essays | Distinctive serif for headlines or reading text, paired with a restrained sans for metadata | Masthead, lead story, secondary stories of different sizes, ruled sections, captions and bylines |
| **Swiss / museum** | Exhibitions, institutions, cultural events, architecture | One strong grotesque or a tightly controlled pair; large confident headings | Strict modular grid, asymmetric placement, square images, generous empty space, one strong accent |
| **Utilitarian / reference** | Documentation, archives, indexes, tools | Highly readable sans or serif; mono only for code and genuine metadata | Compact lists and tables, clear navigation, visible links, minimal decoration |
| **Quiet dark product** | Software and product pages | One well-tuned sans with a few weights; mono for technical details | Near-black layered surfaces, 1px low-contrast borders, real product screenshots, one accent for actions |
| **Studio / portfolio** | Studios, artists, case studies | Expressive display type or a deliberately plain interface that lets work speak | Large work samples, varied image proportions, small quiet navigation, color taken from the work |

Do not blend all five. Pick one and commit. If two projects would end up looking identical, find a detail specific to the subject: its typography, imagery, vocabulary, or organizing structure.

## 2. Anti-AI-slop rules

| Do not use by default | Do this instead |
|---|---|
| Purple-to-blue gradients, gradient text, glowing blobs | Flat background colors; use real photography, artwork, or a single solid color field |
| Glassmorphism and frosted panels | Opaque surfaces separated by spacing, rules, or a slight tonal change |
| Three identical feature cards with icons in circles | A lead feature, an asymmetric layout, a ruled list, or concrete examples with real content |
| A centered hero with an eyebrow pill, headline, subtitle, and two buttons on every page | An opening suited to the content: a masthead, a lead story, a full-width image, a product view, or a start-aligned statement |
| The same rounded card around every piece of content | Unboxed text and images grouped by proximity; use a box only when the content is a distinct interactive or self-contained unit |
| Inter, or any default font, chosen without a reason | A typeface selected for the subject and language, with a clear role for each family |
| Large, uniform corner radii on everything | Square corners or one small, consistent radius system |
| Pale gray text and decorative low-contrast labels | Strong ink colors for reading; secondary text that still meets contrast standards |
| Emoji, generic sparkle icons, abstract 3D illustrations, stock imagery | Real content, purposeful photography, diagrams, or a consistent set of functional icons |
| Repeated scroll-reveal animations, bouncing elements, hover lifts on every item | Static layouts with small, useful feedback for interaction |
| Vague marketing copy, invented statistics, fake testimonials, lorem ipsum | Specific, factual copy in the subject's own voice; use clearly marked placeholders only in drafts |
| An uppercase tracked label above every heading | Labels only when they add information, such as a date, section, or author |

These are defaults, not a ban on every rounded button or centered composition. A deliberate, consistent brand choice is acceptable. Repeating a template pattern without a reason is not.

## 3. Typography

- Use **one or two families**, at most three if the third is a functional monospace. Give each a role. Examples: Newsreader or Source Serif 4 with a grotesque sans; Libre Franklin or Archivo alone in contrasting weights; a system sans for a reference tool. Check that the fonts actually support the page's language.
- Set body text to **16–20px**, usually 18px for long reading. Keep metadata at 12–14px and never use tiny text for essential information.
- Set long-form reading width to **55–75ch**, typically `max-width: 65ch`. Check the rendered line length visually; narrow index columns can be shorter.
- Use body line-height **1.45–1.65**. Use **1.0–1.2** for large Latin headings and **1.2–1.35** for smaller subheadings.
- Choose a scale for the page:
  - Reference or dense news: main heading about **1.5–2.2×** body size.
  - Editorial or product: about **2.5–3.5×**.
  - Poster-like museum or studio opening: about **3.5–5×**, if the text is short.
  - Use roughly 4–6 distinct text sizes. Avoid many nearly identical sizes.
- Create hierarchy with a combination of size, family, weight, and position. Use **two or three weights**, usually 400 and 600–700. Large headings do not have to be bold.
- Slightly tighten tracking on large Latin display type, around **−0.01 to −0.03em**. Keep body tracking normal. Use wide tracking only for short Latin labels, and only if it suits the direction.
- Use `font-variant-numeric: tabular-nums` for tables, prices, dates in columns, timers, and statistics. Oldstyle figures are optional for numbers embedded in editorial prose.
- Use real italics only when the font provides them. Avoid faux styles.
- Use `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs where supported. Avoid manual line breaks that fail on mobile.
- Load only the weights needed and specify fallback fonts with similar proportions.

## 4. Grid, layout and composition

- Choose one main container: **1120–1360px** for most pages, up to about 1440–1600px for image-heavy galleries. Keep reading text much narrower than the outer container.
- Use a **12-column** desktop grid, or a simpler 6-column grid. Vary spans according to importance: 7/5, 8/4, or a full-width lead followed by smaller items. Equal columns are fine for genuinely equivalent items.
- Align elements to shared edges. Asymmetry should look intentional, not random.
- Separate content first with **space**, then with **1px rules**, and only then with a background or border.
- Keep navigation quiet: a clear identity, a few well-named links, and one primary action if needed. Use smaller type than the main content while keeping links readable and easy to tap.
- Establish one clear focal point per screen. Let real images carry visual weight. Use consistent cropping within a series, preserve aspect ratios, and add captions or credits when relevant.
- Vary the rhythm down the page: dense information followed by a pause, a wide image followed by a narrow text block. Do not repeat the same section template from top to bottom.
- Prefer start alignment for text. Center only short, specific elements when the chosen direction calls for it.
- Use a spacing scale such as **4, 8, 12, 16, 24, 32, 48, 64, 96, 128px**. Keep related elements closer together than unrelated ones.
- Set section spacing by density: about **32–56px** for news and reference pages, **64–96px** for editorial and cultural pages, and up to **128px** for spacious product or portfolio pages. Reduce on mobile.

## 5. Color and surfaces

- Use approximately **90% neutral background and text, 8% secondary tones, 2% accent**. This is a starting proportion. A poster or type specimen can use a large solid accent field if the rest of the page remains restrained.
- Define a small palette: background, primary text, secondary text, divider, optional secondary surface, and **one accent**. Add another accent only if it encodes a real distinction.
- Use strong ink-on-paper contrast. Examples: #1a1a1a on #ffffff, #22211f on #f6f3ec, or #f5f5f2 on #111111.
- Meet WCAG contrast: at least **4.5:1** for normal text and **3:1** for large text. Aim for **7:1 or higher** for long-form body text. Check text placed over images.
- Use the accent consistently for links, primary actions, selection, or a meaningful category. Do not rely on color alone to convey meaning.
- Avoid decorative gradients. Functional gradients are acceptable for making a caption readable over a photograph.
- Avoid drop shadows on static content. Use a subtle shadow only for elements that actually float, such as menus and dialogs.
- In dark mode, separate layers with small differences in surface tone and thin borders. Keep primary text slightly off-white.

## 6. Micro-details and responsive behavior

- Default radius: **0–4px** for editorial, museum, and reference designs. Product interfaces may use **6–10px** consistently. Use pills only as a deliberate, repeated control style.
- Use crisp **1px** borders. A stronger 2–3px rule can mark the start of a major section.
- Make inline links recognizable by underlining them or by another clear distinction. Use `text-underline-offset: 0.2em` and a thin underline.
- Give hover, active, visited where useful, selected, disabled, and error states consistent treatments. Do not depend on hover alone.
- Provide a clearly visible keyboard focus, for example `outline: 2px solid currentColor; outline-offset: 3px`, adjusted for contrast. Never remove focus indicators without a replacement.
- Keep transitions short, around **120–200ms**, and respect `prefers-reduced-motion`.
- Use semantic HTML, one logical heading structure, descriptive alt text, and labels for form controls.
- On mobile, preserve the content order and the main focal point. Reduce large headings with `clamp()`, collapse columns, and keep side padding around **16–24px**. Do not simply shrink desktop text.
- Make touch targets at least **44 × 44px** where practical. Prevent horizontal overflow. Let wide tables scroll inside their own container.
- Design empty, loading, and error states with the same typography and tone as the rest of the page.

## 7. Hebrew & RTL Craft

### Start with the document

```html
<html lang="he" dir="rtl">
```

Set direction on the root, not separately on each component. For a Hebrew section inside another language, set `lang="he" dir="rtl"` on that section.

### Hebrew typography

- Choose fonts with genuine Hebrew support:
  - **Editorial:** Frank Ruhl Libre or Noto Serif Hebrew for headings, with Heebo, Assistant, or David Libre for body text. David Libre also works for literary reading.
  - **Museum / Swiss:** Heebo or Assistant, using strong size and weight contrast.
  - **Utilitarian / product:** IBM Plex Sans Hebrew, Assistant, or Heebo.
  - **Friendly / studio:** Rubik, or Noto Serif Hebrew paired with Rubik.
- Use at most two Hebrew families. Check the visual balance between Hebrew and Latin glyphs; pair Latin text with a compatible family if the Hebrew font's Latin is weak.
- Hebrew body text: **17–19px**, line-height **1.55–1.75**, slightly looser than comparable Latin text. Increase to about **1.8–2** when niqqud is present, and make sure niqqud is not clipped.
- Hebrew headings: line-height about **1.15–1.3**; allow more room for niqqud. Do not copy extremely tight Latin display leading.
- Keep Hebrew letter-spacing **normal**. Do not apply negative display tracking or wide uppercase-style tracking to Hebrew. Hebrew has no uppercase or lowercase, so do not use `text-transform: uppercase` to create hierarchy.
- Avoid synthetic italics for Hebrew. Use weight, color, or a different Hebrew family for emphasis.
- Check Hebrew line length visually, aiming for roughly **45–70 characters** per line. The `ch` unit is based on Latin digits and is only an approximation for Hebrew.

### Logical layout

- Use `margin-inline`, `padding-inline`, `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `border-inline-start`, and `text-align: start`.
- Do not write `left` / `right` for layout that should follow reading direction. Physical properties are appropriate only for things that are physically fixed regardless of language.
- Use `start` and `end` in grid and flex alignment. Let flexbox and grid follow the document direction.
- Mirror icons that indicate reading direction: back, forward, next, previous, breadcrumbs, reply, and directional chevrons. In Hebrew, "next" points **left (←)** and "back" points **right (→)**.
- Do not mirror clocks, check marks, logos, media playback controls, photographs, or other symbols whose meaning is not directional.
- Keep DOM order logical. Avoid reversing layouts with visual ordering that breaks keyboard or screen-reader order.

### Mixed Hebrew, English, and numbers

- Isolate inline foreign-language fragments with `<bdi>`, or use `<bdi dir="ltr">…</bdi>` for known LTR content.
- Set standalone URLs, email addresses, phone numbers, code, and technical identifiers to `dir="ltr"`. Use `<pre dir="ltr"><code>…</code></pre>` for code blocks.
- Use `dir="auto"` for user-generated content whose language is unknown.
- Keep punctuation outside isolated fragments when it belongs to the Hebrew sentence. Test strings such as `גרסה 2.4 (Beta)`, `+972 50-123-4567`, prices in ₪, percentages, and dates.
- Use proper Hebrew punctuation: maqaf ־ where appropriate, and gershayim ״ and geresh ׳ in Hebrew abbreviations when the content calls for typographic Hebrew. Remain consistent with the existing content.
- Write labels, validation messages, dates, and accessibility text in natural Hebrew. Use `Intl.DateTimeFormat('he-IL')` and `Intl.NumberFormat('he-IL')` for localized formatting.
- Align numeric table columns consistently; numbers themselves remain LTR within an RTL table.

## 8. Pre-delivery self-critique

Render the page and inspect screenshots at desktop (around 1440px) and mobile (around 390px). Fix problems before delivering.

1. **Identity:** Does this look like a real human studio built it for this subject, or like a default AI template? Could the same layout belong to an unrelated product after swapping the logo?
2. **Hierarchy:** Is it clear what to look at first? Is there one dominant focal point in the opening screen?
3. **Content:** Is all copy specific and real? Are images relevant and well cropped?
4. **Typography:** Are font choices intentional, loaded correctly, and readable? Are line lengths and heading wraps good?
5. **Layout:** Do elements align to the grid? Is spacing consistent? Can any unnecessary cards, borders, or decorations be removed?
6. **Color:** Is the accent used purposefully? Does all text meet contrast requirements?
7. **Details:** Are borders, radii, links, focus states, and image crops consistent?
8. **Responsive and accessible:** Does the page work on mobile, by keyboard, and with reduced motion? Is there any overflow or clipped text?
9. **RTL:** If Hebrew, does the entire page read naturally from right to left? Are directional icons correct, and are mixed-language strings and numbers displayed properly?

If the answer to the first question is "a default AI template," revise the direction rather than adding more decoration.
