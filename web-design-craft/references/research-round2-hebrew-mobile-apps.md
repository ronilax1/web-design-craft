# Web Design Craft — Research Round 2

Collected 29 December 2026 (Asia/Jerusalem). Round 2 adds 11 new sites measured at desktop and mobile, a mobile pass over the 20 round-1 sites, form measurements, and sourced principles for app and software UI.

Files: raw JSON and screenshots in \`round2/evidence/\` (\`key.json\` = desktop 1440 run, \`key.m.json\` = mobile run; \`key.m.jpg\` = 390px screenshot). Scripts: \`round2/inspect.cjs\` (copy of round-1 \`inspect.cjs\` with paths moved to round2, a direct-mobile mode, and a mobile user agent), \`round2/extract.js\` (unchanged round-1 extractor), \`round2/mobile.js\` (new mobile metrics), \`round2/forms.js\` (form metrics). Summaries: \`brief-a.txt\`, \`brief-b.txt\`, \`mob1.txt\`, \`mob2.txt\`. Official guideline texts saved in \`round2/sources/\`.

## Methodology

- **Desktop:** 1440 × 1000, same extractor as round 1 (computed styles of visible elements plus stylesheet text through Chrome's CSS domain).
- **Mobile:** pages were **loaded directly** at 390 × 844 with a mobile user agent (Android Chrome) and deviceScaleFactor 2, then scrolled briefly. This differs from round 1, which resized an already loaded desktop page; round 1 noted those mobile values were inconsistent, so round 2 replaces them.
- Mobile metrics: body size, H1 and largest heading sizes, paragraph styles, side offsets of text blocks, menu buttons (label, size, position), visible header/nav links, fixed bottom bars, link/button heights, grid column counts, and visible inputs with labels.
- **Caveats.**
  - Side-offset counts include off-canvas menus and carousel slides (negative values), so side padding is reported only where the most frequent value is consistent and checked against the screenshot.
  - The touch-target statistic counts every visible link and button, including large card links, so medians are inflated; menu-button sizes and input heights are the reliable touch figures.
  - Grid column counts include layout grids built from named tracks (Guardian, Haaretz), which do not equal visual columns.
  - Cookie banners were left untouched and cover part of some screenshots (GOV.UK, Guardian, Diptyque, Bezalel, Kan).
  - Body font-size on \`body\` is not always the reading size (MoMA and Alef set body to 10px); paragraph styles are used for reading size.
  - Font names are CSS family names as declared.

### Coverage and substitutions

| Requested | Measured | Note |
|---|---|---|
| calcalist.co.il | yes | |
| imj.org.il/he | yes | First desktop capture happened before the hero loaded; re-run with a longer wait. |
| bezalel.ac.il | yes | First capture was blank; the page renders after ~15 s. Re-run. |
| fontimonim.com | **fontimonim.co.il** | fontimonim.com serves a self-signed certificate and closes connections; the foundry's live site is fontimonim.co.il (same brand, archived there through Dec 2026). |
| gov.il/he | yes | |
| gov.uk | yes, plus GOV.UK Design System component examples | |
| aesop.com | **Diptyque** (uk.diptyqueparis.com) | aesop.com returned HTTP 403 with a Cloudflare check. A Wayback copy loaded without CSS. Diptyque is a comparable restrained fragrance/beauty store. Le Labo showed only a location gate. |
| muji.com | **muji.eu** | muji.com redirected to a Japanese "view-only" maintenance page (measured, limited value). muji.eu is the MUJI online store. muji.us uses Open Sans/Roboto and looked less like MUJI's identity. |
| developer.mozilla.org | yes, plus one article page (CSS grid layout) | Homepage includes ad banners. |
| pudding.cool | yes, plus one story (2026/05/kpop-generations) | |
| bloomberg.com/businessweek | yes | Top of page is an ad. |

Round-1 mobile pass: all 20 round-1 sites loaded at 390px (New Yorker, Guardian, Aeon, Smashing, MoMA, Tate, Vitra, Rijksmuseum, Stripe, Linear, Apple, Wikipedia, iA, Pentagram, Klim, Are.na, Haaretz, Kan, Tel Aviv Museum, AlefAlefAlef).

---

## Part A — New sites

### Hebrew / RTL

#### Calcalist — calcalist.co.il (business news)
- **Type:** ShualBold for headlines, Open Sans Hebrew for text and metadata. Headline styles 21/19px and 18/16px (line-height **smaller** than font size); lead headline 35/32px. Text 13/14.95px, 14/18px, 16/19px; metadata 10–12px. Nav 17/20px Shual.
- **Layout:** dense newspaper; flex rows, content width about 1210px. Lead story: headline to the right of a 580 × 330px photo; a markets panel on the left with index values, point changes and percentages.
- **Color:** black on white; red #c82027 / #d01e25 for section labels and accents; page background #ebebeb.
- **Details:** 97 elements with small shadows (mostly 0 1px 3px grey); radii mostly circles/pills; 23 hairlines. Many links keep the browser default #0000ee (110 recorded).
- **RTL:** \`lang="he"\`, **no \`dir\` on html or body; computed direction of html and body is \`ltr\`**, yet 265 text elements compute \`direction: rtl\` and \`text-align: start\`, so RTL is set on inner containers. One \`div[dir=ltr]\` (a slider). CSS: 74 logical vs 525 physical spacing declarations. Mixed Hebrew/Latin/number headlines rely on the bidi algorithm; mobile nav headings use \`unicode-bidi: plaintext\`.
- **Mobile (390):** lead headline 25/21px; header 56px with centered logo and hamburger on the left (end side); side padding about 10px.

#### Israel Museum — imj.org.il/he
- **Type:** Simpler (simplerregular / simplerbold). Body 18/25.7px; hero/exhibition H2 28/30.8px; some 26px text with +0.75px letter-spacing and 16px simplerbold with +1.25px.
- **Layout:** full-screen photographic slides (fullPage-style), transparent header over the image; content width 1280px.
- **Color:** white text over photography; red logo; greys #737373, #cccccc.
- **Details:** outlined rectangular buttons (1px #cccccc, 16px text); 30 hairlines; almost no rounding.
- **RTL:** \`html[dir=rtl]\`; 8 paragraphs carry \`dir="RTL"\` (uppercase value); 4 \`div[dir=ltr]\`. Address and phone lines use \`unicode-bidi: isolate\`. CSS uses **0 logical** vs 534 physical spacing declarations, with \`[dir="rtl"]\` overrides using \`float: right/left\`. A global rule \`*:focus { outline: none!important; }\` removes focus indicators.
- **Mobile:** hamburger on the **right** (start side), logo centered, info and search icons on the left; slide titles 30px H1; side padding about 20px.

#### Bezalel — bezalel.ac.il
- **Type:** one family, Abraham. Body 18/26px; section titles 52/60px weight 900 shown **trilingually** (Hebrew, Arabic, English in one heading, e.g. "חדשות أخبارنا News"); other headings 28/33px weight 700, 32/42px weight 300, 34px weight 100. Small captions 14/22.96px.
- **Layout:** expressive poster carousel; grids with 12px and 26px gaps; side padding about 91px on desktop containers.
- **Color:** black and white with poster artwork colors; cookie buttons use bright green #00fb00.
- **Details:** 253 recorded 1px black borders; pill buttons (9999px, 42px).
- **RTL:** \`html[dir=rtl]\`; alignments start 132, right 71, end 45. 9 logical vs 1074 physical declarations. Uses geresh/gershayim (׳ ״) in Hebrew text. **Form:** labels "שם מלא", "טלפון", "מייל", "מחלקה" at 18px; inputs 35px tall, square; the **phone input is \`dir="ltr"\`** while name and email inputs are \`dir="rtl"\`.
- **Mobile:** hamburger on the left (end side), 42 × 32px; section title 42px; side padding about 20px; cookie banner as a bottom sheet.

#### Fontimonim — fontimonim.co.il (Hebrew type foundry, by AlefAlefAlef)
- **Type:** interface in teom at very small sizes (body 9.6px; UI text 12–14.4px); each font shown as a specimen line at about 67–73px in its own family (otiyoti 69.12px, rugatka 72.96/70.7px, oron-classic 67.6px with −0.41px tracking, lublin, herschel). Specimen rows have a small label column on the right.
- **Color:** #222222 on white; blue #2233ee links; red #ee1100; mint #62ffbc banner.
- **Details:** 2px radii; no shadows; hairlines translucent black.
- **RTL:** \`html lang="he-IL" dir="rtl"\`. **24 \`<bdi>\` elements and 24 \`span[dir=auto]\`**, used around prices ("111 ₪") and specimen numbers; CSS sets \`.rtl.woocommerce .price_label { direction: ltr; unicode-bidi: embed }\` and overrides \`bdi { unicode-bidi: inherit }\`. Specimen text input placeholder "הקלידו בעברית", 19.2px, 1px #222222 border, square.
- **Mobile:** \`<meta name=viewport content="width=1180">\`; at a 390px device width the layout viewport is **1260px**, i.e. the desktop page is scaled down rather than reflowed. UI text becomes tiny on phones.

#### gov.il — gov.il/he (Israeli government services)
- **Type:** Rubik only. Body 16/24px with **letter-spacing 0.26px**; 14px styles with 0.2–0.22px. Main heading 39.3/44px weight 400; section heading 32/28px weight 700.
- **Layout:** centered search-first opening; container 1400px with 100px side padding; heading max-width 704px; search field about 761px wide.
- **Color:** dark blue #0c3058 text on pale blue #f1f7ff (12.34:1); blue header; links #0068f5; gradient pill for the AI assistant.
- **Details:** radii 8px (33) and 6px; 30 soft shadows; suggestion chips are pills (radius 20px, 14px text, 1px #8596af).
- **RTL:** \`lang="he"\`, **\`dir="rtl"\` on \`body\`** (not html). 374 logical vs 336 physical spacing declarations; 65 logical text alignments. Mixed strings such as "עוזר ה- AI הממשלתי" and "הכנסת ה- 26" use \`unicode-bidi: isolate\`.
- **Forms:** search input has placeholder "מה השאלה שלך?" and no visible label; input 14px on mobile.
- **Mobile:** body 14px; main heading 28px; hamburger 32 × 32px on the left (end side), logo centered.

### New categories

#### GOV.UK — gov.uk (public service)
- **Type:** GDS Transport. Body **19/25px**; homepage H1 64/76.8px weight 700 white on blue #1d70b8; section heading 36/40px.
- **Layout:** width container **960px**; text capped at 640px (sampled paragraph 580px, ≈48.6ch); "Popular" links in three 330px columns.
- **Color:** #0b0c0c text (19.59:1), links #1a65a6 underlined (offset ≈3px, 1px), blue #1d70b8 header, green #0f7a52 buttons.
- **Details:** **0 rounded elements**; buttons square with a 2–3px darker bottom shadow (e.g. #083d29 0 2px 0); hover thickens link underlines.
- **Mobile:** H1 40px (64 → 40); body stays 19px in content styles, 16px recorded for some paragraphs; side padding about 24px; "Menu" text button with chevron; search input 292 × 50px, 19px, visible label "Search" 19px bold.
- **Design System type scale (official):** large screens 48/50, 36/40, 24/30, 19/25, 16/20; small screens (<640px) 32/35, 27/30, 21/25, **19/25 unchanged**, 16/20. Every line-height is a multiple of 5px. ([type scale](https://design-system.service.gov.uk/styles/type-scale/))

#### GOV.UK Design System form examples (measured at 1440)
- Text input: label "What is the name of the event?" **27px bold above** the field; input **330 × 40px**, 19px text, **2px solid #0b0c0c** border, radius 0, padding 5px.
- Radios: legend "Where do you live?" 27px bold; radio inputs **44 × 44px**; option labels 19px beside them.
- Error: day/month/year inputs 52, 52 and 86px wide × 40px, \`inputmode="numeric"\`, borders turn **2px #ca3535**; error text 19px #ca3535 prefixed "Error:"; hint "For example, 27 3 2007".
- Button "Save and continue": 330 × 38px, 19px, green #0f7a52, square, bottom shadow.
- Question-page pattern (official): one question per page; label or legend is the page heading; always a Back link, heading and Continue button; mark optional fields "(optional)" and **never mark mandatory fields with asterisks**. ([question pages](https://design-system.service.gov.uk/patterns/question-pages/), [labels as headings](https://design-system.service.gov.uk/get-started/labels-legends-headings/))

#### MUJI — muji.eu (commerce; replaces muji.com maintenance page)
- **Type:** Helvetica. Body 16/24px; cards 20/27px weight 700; sale numerals up to 165.6px.
- **Color:** #3c3c43 text (10.94:1), warm grey #f5f3f2, sale panel tan #d6ad7f with dark red #7f0019.
- **Layout:** banner split 488 / 936px; product/story rows of four 298px columns; paragraph 620px.
- **Details:** "SHOP ALL" button square (radius 0), category buttons 3.5px; 176 borders 1px #7f0019; 93 hairlines.
- **Mobile:** hamburger left; search field; sale block stacked and centered; some two-column 175px grids remain.
- muji.com (JP maintenance page): Helvetica Neue, 16/25.6px, warm grey #f2f1ed background, **0 radii, 0 shadows**, four 288px columns.

#### Diptyque — uk.diptyqueparis.com (commerce; substitute for Aesop)
- **Type:** Apercu Pro for UI and text (mostly **weight 300**, 12–16px), Diptyque Saint Germain for headings (H2 32/38px weight 400).
- **Color:** black, #4d4d4d secondary; white and #f8f8f8 surfaces; dark photographic hero.
- **Details:** "Shop now" button black, **radius 0**, 14px; inputs 1px #717171, radius 2px, 46–48px tall; newsletter label "Enter your email address*".
- **Mobile:** hamburger and search on the left, account and bag on the right; H2 28px.

#### MDN Web Docs — developer.mozilla.org (documentation)
- **Type:** Inter (homepage and article), JetBrains Mono for code. Article body **16/28px (1.75)**; H1 40/50px weight 400; H2 32/40px. Homepage hero H1 40/60px.
- **Layout:** article grid with a 280.5px left sidebar and **768px content column** (sampled paragraph ≈76ch); right "In this article" column.
- **Color:** black text; links #044c9f underlined; dark hero #212426; surfaces #f7f7f8.
- **Details:** radius 4px on article elements; 9 four-sided bordered cards on the homepage; no decorative shadows.
- **Mobile:** H1 stays 40px; hamburger 46 × 46px; side padding about 16–33px.

#### The Pudding — pudding.cool (data storytelling)
- **Index:** Atlas Grotesk 16/22.4px text; story titles Gooper SemiCondensed 32/32px weight 700, −0.8px; metadata Atlas Typewriter 12.8–14px; issue numbers in outlined pills (#230). Each story card sits on its own flat color field (green, red, blue, ochre, magenta...). Teaser text #6d6d6d (5.17:1). Three 426px columns in a 1280px container.
- **Story page:** its own art direction: ABC Diatype 16/22.4px body, ABC Maxi Plus 92/101.2px uppercase section titles, illustrated pastel scenes, 560px text column (≈57.7ch). Focus style 2px outline with offset.
- **Mobile:** story cards stack to one column; "MORE" menu button 102 × 56px; search input 44px tall; side padding about 16px.

#### Bloomberg Businessweek — bloomberg.com/businessweek (bold editorial)
- **Type:** BWHaasGroteskWeb text, BWHaasHead headlines. Lead headline **48/50.4px weight 900**, centered, tracking −0.4px; byline 18px weight 900; section title "Bloomberg Businessweek" in heavy grotesque; body styles 14–16px.
- **Layout:** lead split about 900 / 424px (image left, headline right on desktop); modules with 32px 35px padding; container about 1324px.
- **Color:** black/#3c3c3c on white; dark nav #1c1c1c; 70 hairlines, mostly 1px #b3b3b3; no shadows.
- **Mobile:** image stacked above a centered headline at 36/37.8px; hamburger left 48 × 53px; side padding about 18px.

---

## Part B — Mobile pass (390px, loaded directly)

| Site | Desktop main heading → mobile | Mobile reading text | Side padding (observed) | Mobile nav pattern | Menu button size |
|---|---|---|---|---|---|
| New Yorker | lead 36 → 28 | 17/24 | 24 | hamburger left, centered masthead | 56 × 56 |
| Guardian | lead 34; section H2 28 → 24 | 14–17 | 10–18 | visible section links (News, Opinion...) + menu button | section links 44 tall |
| Aeon | H1 72 → (no heading captured) | 16/24 | 24 | "MENU" text button | 39 × 16 |
| Smashing | lead H2 44.7 → 31.1 | 18/27.8 | 21 | "Menu" button, some visible links | 112 × 47 |
| MoMA | H1 60 → 32 | 16/21.3 | 22–23 | fixed header 83px | — |
| Tate | H1 58 → 32 | 16/25.6 | 16–24 | header 64px | — |
| Vitra | H1 50 → 30 | 17–20 | 20 | "Open Menu" | 50 × 70 |
| Rijksmuseum | H1 21.8 → 19.2 | 16.1 | 21 | menu icon | 50 × 50 |
| Stripe | H1 48 → 34 | 16 | 16 | hamburger right | 40 × 40 |
| Linear | H1 44 → 24 | 15–16 | ~23 | menu button | 64 × 64 |
| Apple | tile heading 56 → 32 | 17/25 | centered tiles, ~16–48 | search, bag, hamburger right; icons 48 × 48 | 48 × 48 |
| Wikipedia | H1 28.8 → 27.2 | 16/26.4 | 16 | menu icon, 44px controls | 44 × 44 |
| iA | largest 27.2 → 23.1 | 16.5 | ~44 | menu | 43 × 39 |
| Pentagram | largest 52 → 36 | 17/25 | 12 | hamburger right | 60 × 60 |
| Klim | — | 14 | ~10 | ☰ | 32 × 28 |
| Are.na | H1 19.2 → 19.2 | 19.2/27.8 | 15 | no menu detected | — |
| Haaretz | H1 31 → 21 | 16 | ~12–24 | **bottom tab bar** (podcasts, notifications, home, personal area, settings) | — |
| Kan | H1 28 → 24 | 16/19.2 | ~28 | hamburger left + horizontal category chips | 54 × 42 |
| Tel Aviv Museum | largest 56 → (none captured) | 15–22 | 12–24 | header 100px | — |
| AlefAlefAlef | — | 15.4 | 16–24 | visible index links | links 20 tall |
| Calcalist | lead 35 → 25 | — | ~10 | hamburger left, centered logo | — |
| Israel Museum | slide titles → 30 | 18 | ~20 | hamburger right | — |
| Bezalel | section 52 → 42 | 16–18 | 20 | hamburger left | 42 × 32 |
| Fontimonim | unchanged | — | — | desktop layout scaled (viewport width=1180) | — |
| gov.il | heading 39.3 → 28 | 14/21 | 16 | hamburger left | 32 × 32 |
| GOV.UK | H1 64 → 40 | 16–19 | 24 | "Menu" text + search | — |
| MUJI EU | — | 16/24 | 16–20 | hamburger left | 44 × 55 |
| MDN | H1 40 → 40 | 16 | 16–33 | hamburger right | 46 × 46 |
| Pudding | titles 32 → 24 | 16/22.4 | 16 | "MORE" button | 102 × 56 |
| Businessweek | lead 48 → 36 | 14–16 | 18 | hamburger left | 48 × 53 |
| Diptyque | H2 32 → 28 | 16 | 16–32 | hamburger left | 24 × 24 |

Horizontal overflow: none of the 31 mobile loads reported \`scrollWidth\` greater than the viewport (Fontimonim avoids overflow by scaling a 1180px layout).

Grid collapse: multi-column desktop grids mostly become one column (Aeon, Rijksmuseum, MoMA, Pudding, Diptyque mostly single-column). Some keep two columns on purpose: MUJI EU product tiles (175px × 2), Businessweek (168px × 2), Haaretz story pairs, Apple small two-column grids.

---

## Part C — Apps and software UI (sourced)

Native apps were not measured. Sources are official guidelines and official design write-ups. No public web version of Things, iA Writer or the Linear app was measured (login required or native only).

### Apple Human Interface Guidelines
- **Type sizes** ([Typography](https://developer.apple.com/design/human-interface-guidelines/typography)): default / minimum text size iOS, iPadOS **17 / 11 pt**; macOS **13 / 10 pt**. iOS Dynamic Type "Large" (default): Body 17/22, Headline 17/22 Semibold, Title 1 28/34, Large Title 34/41, Footnote 13/18, Caption 1 12/16, Caption 2 11/13. macOS: Body 13/16, Large Title 26/32. Thin custom fonts should be set larger than recommended.
- **Targets** ([Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility), [Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons)): default control size iOS 44 × 44 pt (minimum 28 × 28), macOS 28 × 28 (minimum 20 × 20). Buttons need a hit region of at least 44 × 44 pt and always a press state. About 12 pt padding around bezeled elements, about 24 pt around unbezeled ones. Contrast 4.5:1 up to 17 pt, 3:1 for 18 pt and larger or bold text.
- **Navigation** ([Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars), [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars)): tab bars navigate between top-level sections, not actions; five or fewer default tabs; sidebars sit on the leading side and need space, otherwise use a tab bar.
- **Dark mode** ([Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode)): avoid an app-specific appearance setting; use semantic colors that adapt; dark palettes are not simple inversions.
- **Fields** ([Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)): placeholder text disappears while typing, so also provide a separate label; size a field to the expected input.
- **Keyboard** ([Keyboards](https://developer.apple.com/design/human-interface-guidelines/keyboards)): support standard shortcuts; primary buttons can respond to Return.
- **RTL** ([Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left)):
  - System components flip automatically; adjust alignment if not.
  - Align a paragraph (three or more lines) by **its own language**, not the context; one- and two-line blocks follow the context.
  - Use one consistent alignment for all items in a list, even items in another script.
  - Hebrew uses Western Arabic numerals. Never reverse digits inside a number, phone number or card number.
  - Reverse the order of numerals that show progress or counting direction, and flip sliders/progress controls along with their start/end glyphs.
  - Flip back/next controls; do not flip controls that point to a real direction.
  - Hebrew or Arabic text next to uppercase Latin can look too small; increasing the RTL text by about **2 pt** often balances it.
  - Do not flip photos, logos, checkmarks, clocks; flip icons that represent text direction or forward/backward motion; localize icons that contain letters.

### Google Material 3
- **Type scale tokens** (material-web v0.192 token file, [source](https://github.com/material-components/material-web/blob/main/tokens/versions/v0_192/_md-sys-typescale.scss)): Body Large 16/24 weight 400 tracking 0.5px; Body Medium 14/20; Body Small 12/16; Label Large 14/20 weight 500; Label Medium 12/16 weight 500; Label Small 11/16 weight 500; Title Large 22/28; Title Medium 16/24 weight 500; Headline Small 24/32; Headline Large 32/40. The M3 page says no product uses all styles; choose a subset ([Typography](https://m3.material.io/styles/typography/type-scale-tokens)).
- **RTL** ([Bidirectionality & RTL](https://m3.material.io/foundations/layout/bidirectionality-rtl)):
  - Mirror layout; components use "leading"/"trailing" naming.
  - Common RTL problems: text entry, cursor position, punctuation, phone numbers, URLs. Do not reverse email username/domain; do not apply LTR direction to RTL content.
  - Mirror directional icons such as back/forward and send.
  - **Hebrew exceptions:** timelines and media controls keep LTR direction; linear progress indicators move right-to-left for most RTL languages **except Hebrew, where they remain LTR**.
  - Media player controls are always LTR; clocks stay clockwise; list-detail, feed and supporting-pane layouts mirror; badges move to the opposite corner.

### GOV.UK Design System
Covered above: 19px body that does not shrink on small screens, labels above fields, 2px black input borders, 40px inputs, 44px radios, error text plus red border, one question per page.

### Linear (app)
- 2024 redesign: adjusted sidebar, tabs, headers and panels "to reduce visual noise, maintain visual alignment, and increase the hierarchy and density of navigation elements"; aligned labels, icons and buttons in the sidebar. ([part II](https://linear.app/now/how-we-redesigned-the-linear-ui))
- 2026 refresh: "Don't compete for attention you haven't earned" — navigation sidebar made dimmer so content takes precedence; fewer and smaller icons; "Structure should be felt not seen" — fewer separators, softer contrast. Keeps "rich density of information without letting the interface feel overwhelming". ([refresh](https://linear.app/now/behind-the-latest-design-refresh))
- Keyboard: single-key shortcut "C" opens issue creation ([Issues](https://linear.app/docs/select-issues))

### Figma (UI3)
- Goal: keep work center stage. Floating panels were reversed after beta because they cramped the canvas and slowed people down; panels returned to fixed, resizable. Minimize UI collapses panels. Blend mode hidden behind an icon slowed users because the current value needed a tooltip; an inline dropdown was used instead. Clip content went back to a checkbox as "the most clear, efficient control". Visible labels match aria-labels. ([UI3](https://www.figma.com/blog/our-approach-to-designing-ui3/))

### Raycast
- Keyboard-first launcher; v1 built custom rows and shortcuts rather than standard components for power-user workflows. Quality test: "a wrong animation, a hover state that doesn't belong, a popover that clips at the window edge" means it doesn't feel native. ([deep dive](https://www.raycast.com/blog/a-technical-deep-dive-into-the-new-raycast))

### iA Writer
- Focus Mode dims everything except the current sentence or paragraph; Typewriter mode keeps the cursor vertically centered. ([Focus Mode](https://ia.net/writer/support/editor/focus-mode))
- Responsive type: font size changes with window width in three steps, keeping line breaks; larger size for difficult writing, medium for editing, small for reading. ([Responsiveness](https://ia.net/topics/bringing-responsiveness-the-app-world))

### Things 3
- Opening a to-do turns it into "a clear white piece of paper"; extra fields (tags, checklist, dates) are "neatly tucked away in the corner until you need them". ([What's new](https://culturedcode.com/things/features/))

### Notion
- Keyboard-first: cmd/ctrl+K or P for search/jump, cmd/ctrl+[ and ] for back/forward, slash commands. The shortcuts page notes they are documented for QWERTY and "internationalization is on the roadmap". ([shortcuts](https://www.notion.com/help/keyboard-shortcuts))

### Israeli app / Hebrew product UI
- No official public Israeli app design system was found and verified in this round. The Israeli Hebrew product UI evidence is gov.il (measured above): Rubik, dark blue on pale blue, search-first, \`dir\` on body, logical properties roughly equal to physical ones, bidi isolation for mixed Hebrew/Latin.

---

## Cross-cutting findings

1. **Mobile keeps reading size and shrinks display size.** Across 31 mobile loads, reading text mostly stays 16–19px (GOV.UK body 19px on small screens by design). Large headings drop to roughly half to two-thirds: MoMA 60 → 32, Tate 58 → 32, Linear 44 → 24, GOV.UK 64 → 40, Stripe 48 → 34, Vitra 50 → 30, Businessweek 48 → 36, gov.il 39.3 → 28. Small headings barely change: Wikipedia 28.8 → 27.2, Are.na 19.2 → 19.2, MDN 40 → 40.
2. **Mobile navigation is usually a menu button, placed at the end side.** In Hebrew sites the hamburger sits on the left (Calcalist, Bezalel, gov.il, Kan) except Israel Museum (right). Guardian keeps visible section links plus a menu; Haaretz uses a bottom tab bar like an app; AlefAlefAlef keeps its visible index.
3. **Menu buttons are often smaller than 44px:** Diptyque 24 × 24, gov.il 32 × 32, Klim 32 × 28, Stripe 40 × 40, Bezalel 42 × 32, Kan 54 × 42; others meet it (New Yorker 56, Apple 48, Pentagram 60, Wikipedia 44, MDN 46).
4. **Side padding on mobile clusters at 16–24px**, with outliers at 10–12px (Calcalist ~10, Pentagram 12, Klim ~10, Haaretz ~12).
5. **Public-service forms are plain and explicit:** GOV.UK uses 27px bold labels above 40px inputs with 2px black borders, square corners, 44px radios, red 2px borders plus text for errors, and no asterisks for required fields. Hebrew forms measured: Bezalel sets the phone field to \`dir="ltr"\`; gov.il search relies on a placeholder.
6. **Hebrew letter-spacing is not always normal:** gov.il applies +0.26px on 16px Rubik body text; Israel Museum +0.75px at 26px and +1.25px at 16px; Fontimonim specimen −0.41px. The round-1 rule "keep normal" holds as a default, with small positive tracking seen in Hebrew UI.
7. **Direction is not always set on \`<html>\`:** gov.il sets \`dir="rtl"\` on body; Calcalist sets no dir and its root computes \`ltr\` while content computes \`rtl\`. Both render RTL, but root-level direction is the safer rule.
8. **Bidi isolation appears in commerce and government:** Fontimonim wraps prices in \`<bdi>\` and \`dir="auto"\`; gov.il isolates mixed "ה- AI" strings; Israel Museum isolates address and phone lines.
9. **Logical properties remain minority practice on older Hebrew sites:** Israel Museum 0 logical vs 534 physical; Bezalel 9 vs 1074; Calcalist 74 vs 525; gov.il 374 vs 336.
10. **Commerce restraint:** MUJI (JP maintenance page) 0 radii and 0 shadows; Diptyque square buttons and weight-300 text; both let product photography carry the page.
11. **App UI guidance converges on:** UI text around 13pt (macOS) to 17pt (iOS) with 11pt minimum on iOS; 44pt touch targets; navigation chrome visually quieter than content (Linear); visible labels rather than icon-only controls (Figma); progressive disclosure of secondary fields (Things); keyboard shortcuts and command palettes (Linear, Raycast, Notion).
12. **Hebrew differs from other RTL languages in time direction:** Material keeps linear progress and timelines LTR in Hebrew. Apple says progress controls flip in RTL generally. For Hebrew, follow Material's Hebrew exception and test.
