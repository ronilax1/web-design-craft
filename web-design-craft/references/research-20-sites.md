# Research: 20 established, human-crafted websites

Collected 28 December 2026 (Asia/Jerusalem).

## Methodology

- One batched Node.js script drove headless Google Chrome through the Chrome DevTools Protocol. Desktop viewport: 1440 × 1000. Each page was scrolled briefly to load content, then returned to the top for a screenshot. The same page was subsequently resized to 390 × 844 for a limited mobile check.
- Extracted computed styles from visible elements, plus stylesheet rules through Chrome's CSS domain. Raw measurements and screenshots are in `evidence/`; the collection scripts are `inspect.cjs` and `extract.js`.
- **Substitution:** nytimes.com returned HTTP 403 and no usable content, so Smashing Magazine replaced it in Journalism & Editorial. The other 19 requested sites returned usable pages. All 20 final sites returned HTTP 200.
- Type is written as **font size / line height**. Ratios compare the main visual heading with a representative paragraph; when no meaningful H1 exists, the heading actually used is named. Font names are the CSS family names declared by the site, not necessarily the underlying typeface's commercial name.
- Reading widths are the rendered width of sampled paragraphs. Where given, `ch` is that width divided by the canvas-measured width of the digit "0" in the same font; it is approximate and is not the same as the average number of characters per line.
- Counts cover visible elements, including some consent banners and utility elements. They are descriptive, not exact measures of visual area. Accent counts below refer to the main recorded colors, not every color in the stylesheet.
- Contrast is calculated from the nearest solid ancestor background. Values for text over photographs or gradients are omitted because that calculation would be misleading.
- The sites were not checked for historical authorship; "human-crafted" follows the research brief. These are snapshots of mostly homepages. Some screenshots include cookie dialogs, which were left untouched.
- Mobile measurements come from resizing an already loaded page and were inconsistent on a few sites, so only plausible mobile typography changes are cited.

## Journalism & Editorial

### 1. The New Yorker — newyorker.com
- **Typography:** TNY Adobe Caslon Pro for reading text; TNY Irvin Pro for headlines; Graphik and Neutraface New Yorker for navigation and labels. Common summaries are 17/24px (1.41), weight 400. No visible H1; the lead headline is an H3 at 36/40px, weight 400 (**2.12×**). Section headings are 28px Irvin, weight 400. Graphik navigation is 12–14px, weight 500, with −0.1px tracking.
- **Layout:** 12-column grid with 32px gutters; recorded max-widths 1600px and 1472px. The header uses a symmetric 272 / 896 / 272px arrangement, while the lead story splits text and a tall illustration asymmetrically.
- **Color and composition:** Black and #333333 text on white (21:1 and 12.63:1), with #f6f4ef and black sections. Minor red #db3334 and blue #0879bf text accents. The centered masthead sits above a lead story whose large, square-edged illustration carries most of the color.
- **Spacing and details:** Sampled summaries are 304px (≈35.8ch) and 500px (≈47.6ch) wide. Recorded text-container padding includes 64px 48px 24px. 36 elements have hairline borders, mostly 1px #e5e5e5. Most common nonzero radius is 4px (60 elements); 16 elements use 48px. No box shadows. Hover adds an underline.

### 2. The Guardian — theguardian.com/international
- **Typography:** GH Guardian Headline and GuardianTextSans; Guardian Egyptian Web was also loaded. Frequent styles: GuardianTextSans 14/18.2px weight 400, and headline text 17/19.55px and 20/23px weight 500. No visible H1; the lead headline is 34/39.1px weight 500 (**2.43×** the 14px text). Section H2s are 28/32.2px weight 700. Kerning is enabled.
- **Layout:** Named grid regions: a 1300px grid divides into left, center and right areas of 60px tracks with 20px column gaps. Another row splits 458 / 788px. Containers are capped at 1440px or 1300px.
- **Color and composition:** #121212 on white (18.73:1), gray surfaces #f6f6f6 and #ededed, and a deep blue #052962 masthead. Additional text colors include red #c70000, brown #866d50 and pink #bb3b80. The masthead and lead headline dominate; navigation is small white 14px text.
- **Spacing and details:** Dense newspaper pacing. 95 elements have hairline borders, commonly 1px #dcdcdc or #bababa; only one large element has borders on all four sides. No box shadows. Rounded elements are mostly circles (avatars) and pills. Images sampled are square-cornered. Hover and focus add underlines; one focus rule uses a 5px #0077B6 border. Captions use dark functional gradients over images. Section H2 drops from 28px to 24px on mobile.

### 3. Aeon — aeon.co
- **Typography:** Families declared as `sansFont`, `Aeon Serif Symbol` / `serifFont`, and `monoFont`. Summaries: sans 16/24px (1.5), weight 400. H1: serif 72/72px, weight 600 (**4.5×**). Metadata and section labels use mono, e.g. 13.5/18.9px; the uppercase "POPULAR THIS MONTH" label is 18px mono with 2px tracking.
- **Layout:** 1440px maximum container. Hero grid is 360 / 720 / 360px; lower grids use three 432px columns or four 315px columns, with 52px row gaps and 36px column gaps.
- **Color and composition:** Black on white (21:1). The white hero headline sits over a wide image. Below, flat saturated category blocks in red #9c110d, teal #035a6d and #0c796e, plum #930b51 and ochre #c16e15 distinguish subjects.
- **Spacing and details:** Sampled summary is 432px wide (≈40.3ch). Navigation is 14px, partly black at 65% opacity. Images are square-cornered; the hero image spans 1440 × 576px. Only 15 elements have rounded corners, mostly pills. One shadowed element; no gradient backgrounds. Article links change to 0.8 opacity on hover.

### 4. Smashing Magazine — smashingmagazine.com (replaces nytimes.com)
- **Typography:** Elena for body, Mija for headings, Fira Code for a small amount of code. Main paragraphs 20.41/33.49px (1.64), weight 400. The H1 is the logo; the lead article H2 is 44.72/53.66px, weight 700 (**2.19×**). 248 elements use oldstyle numerals (`onum`); 22 use small caps. CSS also defines tabular figures.
- **Layout:** Asymmetric main layout with 61px, 917px, 0px and 350px tracks: a wide article stream beside a sidebar. A secondary grid has three roughly equal columns within 1224px. Max-widths include 1440px and 800px.
- **Color and composition:** #333333 on white (12.63:1). Strong red #d33a2c header and bylines; blue #006fc6 and #1b71bb; pale tinted side panels. The red header is unusually prominent compared with the other editorial sites.
- **Spacing and details:** One sampled paragraph is unusually wide at 884px (≈82.6ch); this is a counterexample to a strict reading measure. Conference panel padding is about 71px vertically. Consistent signature radius of about 11px. Thick 5px red borders recur. Ten elements have shadows. Links commonly use 1px underlines offset by 1px. Lead H2 becomes 31.07px on mobile.

## Cultural Institutions & Museums

### 5. Museum of Modern Art — moma.org
- **Typography:** MoMA Sans throughout, with a separate MoMA Sans Bold family. Paragraph 18/24px (1.33), weight 400. H1 60/60px, weight 900, tracking −1.2px (**3.33×**). H2 40/40px, weight 900, −0.8px. The same −0.02em tracking recurs across heavy headings.
- **Layout:** 1280px maximum container; inner grids of 1184px switch between two 520px or 568px columns and three 362px columns. Column gaps are 48px.
- **Color and composition:** Black on white. Accent fields of lime #8fc421, turquoise #6bdcc5 and blue #00b7f2. A wide gallery photograph leads into a heavy black welcome heading, with opening hours and a small black visit button beside it.
- **Spacing and details:** Sampled paragraph 774px wide (≈60.3ch). Footer sections have a 128px top margin. **Zero** rounded elements and **zero** box shadows. Borders are black or white, 1px or 3px. CSS defines tabular numbers. H1 becomes 32px on mobile.

### 6. Tate — tate.org.uk
- **Typography:** Tate regular; Arial also appears, including in the consent interface. Paragraphs 17/27px (1.59) and 16/25.6px (1.6), weight 400. Banner H2 46/55px, weight 400, uppercase, tracking 5.06px (**2.71×** the 17px paragraph). The H1 "TATE MEMBERS" is 58/74px with 6.38px tracking. Tate is the exception to tight display tracking: its widely spaced capitals are its signature.
- **Layout:** Containers of 1136px and 1408px; text capped at 720px or 512px. Header is 523 / 90 / 523px around a centered logo. Card lists use four 288px columns.
- **Color and composition:** #1a1a1a on white (17.4:1). Secondary text #767676 (4.54:1). Accent backgrounds turquoise #85dee7 and indigo #394aab; blue links #0072ce. The opening pairs an artwork collage with widely tracked exhibition text.
- **Spacing and details:** Sampled paragraphs are 268px and 364px wide. Article strips use 32px vertical padding. No box shadows; only 12 rounded elements. Navigation is 16px, mostly #313131, without underlines. Article links turn #00569b on hover and keyboard focus. H1 becomes 32px on mobile.

### 7. Vitra — vitra.com/en-un/home
- **Typography:** vitraFuturaV2 and vitraFutura. Paragraphs 20/28px (1.4), weight 400. H1 50/50px, weight 400 (**2.5×**); H2 40/44px, weight 400. Hierarchy comes mainly from size, not boldness.
- **Layout:** Mostly flex layouts; containers capped at 1920px and 1380px, with narrower 620px and 725px limits. A full-width 1440 × 700px hero is followed by pairs of 638 × 359px images.
- **Color and composition:** #101010, #333333 and white text; surfaces #f7f7f7, white, #e6e6e6 and #101010. One main accent field, brick red #9e3a2b, with white text at 6.79:1.
- **Spacing and details:** Generous teaser padding of 80px 72px and newsletter padding of 96px 72px. Sampled paragraphs are 530px (≈50.2ch) and 388px wide. Navigation is 17px #333333. Only five rounded elements, all circular. Three small shadows (0 2px 4px, black 15%). 23 elements have hairlines. Time displays use tabular figures. Hover and focus change some controls to #d43e42. H1 becomes 30px on mobile.

### 8. Rijksmuseum — rijksmuseum.nl/en
- **Typography:** RijksText only. Paragraph 17.4/23.93px (1.375), weight 400. H1 21.81/27.54px, weight 700, uppercase (**1.25×**). The visual scale comes from the giant wordmark and artwork rather than from heading sizes.
- **Layout:** Full-viewport 1440 × 1000px panels, followed by narrower 720px and 680px grids. Header padding 20px vertically and 39.6px horizontally.
- **Color and composition:** White text over dark artwork; dark gray #40474f and black surfaces. A small orange-red #cc4c28 accent marks the ticket action. The opening is dominated by a painting with the museum name stretched across it.
- **Spacing and details:** Sampled paragraph 567px wide (≈57.2ch). No box shadows and no element borders recorded. Radii are only 1px or 2px. Recorded gradients are largely functional: dark overlays for legibility and solid-color lines used as link underlines. Focus outline is 1px white. H1 becomes 19.18px on mobile.

## Classic Tech & Information Craft

### 9. Stripe — stripe.com
- **Typography:** sohne-var throughout; Source Code Pro is also loaded. Uses the `ss01` stylistic set. Paragraphs 16/22.4px (1.4) and 22/24.2px, weight 300. H1 48/55.2px, weight 300, tracking −0.96px (**3×** the 16px paragraph). Some H2s are larger than H1, e.g. 56/57.68px. CSS defines tabular figures.
- **Layout:** 1266px container, 12-column grids with 16px column gaps. Asymmetric rows include 296 / 296 / 592px.
- **Color and composition:** Dark navy #061b31 on white (17.37:1), secondary #50617a (6.3:1), dark section #0d1738, pale #f8fafd. Brand purple #533afd is concentrated in actions and links. Stripe is a deliberate exception: its opening has a large, distinctive multicolor ribbon graphic.
- **Spacing and details:** Section padding 96px vertically. Sampled paragraphs 336px and 817px wide. Most common radii 4px (50) and 6px (22). 47 elements have hairline borders; no computed box shadows. H1 becomes 34px on mobile.

### 10. Linear — linear.app
- **Typography:** Inter Variable with `cv01` and `ss03`, plus Berkeley Mono. Body 16/24px; lead paragraph 18/28px (1.56). H1 44/44px, weight 590, tracking −0.44px (**2.75×** body; 2.44× the lead). Another common heading style is 32px with −0.704px tracking. Seven recorded elements use tabular figures; CSS also defines slashed zeros.
- **Layout:** 1344px grids, including equal halves, four columns, and an asymmetric 894 / 447px split. Some adjacent panels are separated by 1px gaps.
- **Color and composition:** #f7f8f8 on #08090a (18.73:1); secondary #8a8f98 on #08090a (6.13:1); raised surfaces #0f1011 and #101112. The interface itself is nearly monochrome; color comes from the product screenshot.
- **Spacing and details:** Sections use 128px vertical padding. Lead paragraph capped at 480px (≈42.5ch). Navigation is 13px #8a8f98. Borders are 1px white at 8% opacity or #23252a. 29 elements have shadows, many acting as 1px rings. Pills are common for buttons (51 elements); panels use 4–8px and some 20px radii. H1 becomes 24px on mobile. Linear shows that Inter can work when the rest of the system is highly controlled.

### 11. Apple — apple.com
- **Typography:** SF Pro Text and SF Pro Display, separating text and display optical sizes. Body 17/25px (1.47), tracking −0.374px. No visible H1; the "iPhone" H2 is 56/60px, weight 600, tracking −0.28px (**3.29×**). Product descriptions are 21/25px.
- **Layout:** Full-width tiles alternating with two 702px columns separated by 12px. Inner content widths include 930px and 417px.
- **Color and composition:** #1d1d1f on white (16.83:1) or #f5f5f7 (15.46:1), alternating with black tiles. Blue #0066cc / #2997ff identifies actions. Product photography supplies the remaining color.
- **Spacing and details:** Tile padding around 53–56px top and 60–63px bottom. One description is capped at 330px. Navigation is very small, 12px. Apple centers its product tiles and uses pill buttons (34 elements at 980px): a consistent brand system, not a rule that centering is always wrong. No box shadows. The global navigation uses a translucent blur. Focus is a 2px blue outline with 1px offset. The iPhone heading becomes 32px on mobile.

### 12. Wikipedia — en.wikipedia.org/wiki/Typography
- **Typography:** Generic `sans-serif` for body; Linux Libertine, Georgia and other serif fallbacks for headings. Paragraph 16/26px (1.625), weight 400. H1 28.8/39.6px, weight 400 (**1.8×**). Article H2 24/33px, weight 400.
- **Layout:** Outer grid 196 / 1132px; inner grid 912 / 196px, both with 24px gaps. A wide central article sits between two narrow utility columns.
- **Color and composition:** #202122 on white (16.13:1); outer background #f8f9fa. Blue #3366cc is reserved for links; red #bf3c2c appears rarely.
- **Spacing and details:** The sampled article paragraph is 912px wide (≈102.5ch), wider than the recommended reading measure. This is a dense reference layout. 776 elements have a 2px radius. 53 elements have hairlines, commonly 1px #c8ccd1. No gradient backgrounds. Images are small and accompanied by captions. Links underline on hover and focus.

### 13. iA — ia.net
- **Typography:** Custom iASansDay and iASansNight, with discretionary ligatures enabled. Body 22/36.3px (1.65); common paragraphs 16.5/23.1px (1.4). No visible H1; the largest first-screen heading is 27.2/29.92px, weight 700 (**1.65×** the 16.5px paragraph). Other headings are 22.57px with −0.339px tracking. Uses tabular figures in places and oldstyle figures for articles and footnotes.
- **Layout:** 12-column grid capped at 1543.5px; content containers of 1024px, 775px and 720px. Mixes three equal 331px columns with uneven pairs such as 441 / 481px and 252 / 220px.
- **Color and composition:** #1a1a1a on #f9f9f9 (16.53:1). Product panels use distinct flat colors: gray #eeeeee, dark #141414, pale green #dde9e2, blue, red and others.
- **Spacing and details:** Sampled product descriptions are capped near 381px (≈36ch). Navigation is plain 16px text. Radii vary: 41 pills, 29 elements at 12px, 19 at 6px. 12 elements have shadows, generally small. No gradients.

## Design Studios & Type Foundries

### 14. Pentagram — pentagram.com
- **Typography:** A single family, Plain. Dominant text 16/20px (1.25), weight 400; body default 19/25px. The H1 is the 19px wordmark. The largest first-screen heading is an H3 at 52/54.6px, weight 400, tracking −1.04px (**3.25×** the 16px text). 377 elements enable case-sensitive punctuation forms (`case`).
- **Layout:** Container maximum 1728px. The opening combines a large project image with a mosaic of other work, followed by a dark editorial band.
- **Color and composition:** Interface is monochrome: #1a1a1a on white (17.4:1), white on #222222, and grays. All strong color comes from the projects. Some secondary gray is weaker (#767676 at 4.54:1, and #8c8c8c).
- **Spacing and details:** Dark blocks have 96px top margins and 48px vertical padding. Navigation is 16px black text. Most common nonzero radius 4px (68). No box shadows or gradients. Sampled images are square-cornered and use `object-fit: cover`.

### 15. Klim Type Foundry — klim.co.nz
- **Typography:** SOEHNE, plus SOEHNE_IKON. Text is consistently 16px, with line heights of 19, 21.33 or 24px. No visible H1 or H2 recorded; a 36/35.28px weight 600 style exists (**2.25×**). Much of the typographic drama is in the specimen imagery itself. Uses tabular figures and ordinal features selectively.
- **Layout:** 1400px-wide layouts, including 12-column grids with 10px gaps.
- **Color and composition:** White on black (21:1). Large flat specimen fields in yellow #ffcc01, blue #24a7f2, dark teal #3c585f, orange #d33c03 and blue #0000ff. Color changes by specimen rather than decorating small controls.
- **Spacing and details:** The opening image fills nearly the entire viewport; navigation is a thin black bar with 16px text and a menu button. Sampled paragraph 452px wide. Radii are mostly 2px (34 elements). No box shadows or gradients. Hover and focus change the border color of small controls.

### 16. Are.na — are.na
- **Typography:** `areal` throughout. Paragraph and H1 are both 19.2/27.84px (1.45), weight 400 (**1.0×**). H2 uses the same size at weight 700. Secondary text is 12.5/16.88px and 14.4/20.88px. Twelve elements use tabular figures.
- **Layout:** Outer grid 1091 / 250px, maximum 1510px; inner 12-column grids. One row is 390px followed by four 195px columns.
- **Color and composition:** #333333 on white (12.63:1), with #f7f7f7 surfaces. The only prominent accent is dark navy #00075f, used for the sign-up button.
- **Spacing and details:** Main paragraph 648px wide (≈57.6ch). Section padding includes 65px. The page opens like a dictionary entry, with a large amount of empty space before the product image. Radii are mostly 3px (71). Four very faint shadows. Borders are 1px #ededed or #dedede. Hover and focus share background and border changes.

## Hebrew / RTL Craft

### 17. Haaretz — haaretz.co.il
- **Typography:** Declares Open Sans, with Helvetica Neue, Helvetica, Arial and Tahoma fallbacks. Only Open Sans 300 appeared in the loaded-font list, so the actual rendered Hebrew glyphs may include fallback fonts; the computed CSS family is what is reported here. Common paragraphs 16/24px (1.5), weight 400. H1 31/40px (1.29), weight 700 (**1.94×**). H2 27/36px, weight 700. Letter spacing is normal.
- **Layout:** Named grid with a 1224px main area, 28px gutters and 80px outer margins. An asymmetric row splits 834 / 417px. Section row gaps are 56px.
- **Color and composition:** #2d2d2d on white (13.77:1), page background #f3f3f3. Accents: blue #226ee9, magenta #bd1387 and yellow #f7b439. The lead headline sits to the right of its photograph.
- **Spacing and details:** Sampled paragraphs 357px and 397px wide. Sections commonly use 28px padding. 48 elements have hairlines, mostly 1px #e7e7e7. Many elements use a 12px radius. Only one element has a box shadow. Of 387 recorded gradient backgrounds, 381 are gray shimmer-style gradients; this count should not be read as decorative color.
- **RTL:** `<html lang="he" dir="rtl">`. 263 text elements align to `start`. CSS contains 843 logical spacing declarations versus 167 physical left/right margin or padding declarations. Times such as 17:46 are wrapped in `<span dir="ltr">`; an input is also LTR. Some mixed-content blocks use `unicode-bidi: isolate`. H1 becomes 21/28px on mobile.

### 18. Kan — kan.org.il
- **Typography:** SimplerProH-Regular and SimplerProH-Bold, declared as separate families. Common headlines 18/21.6px and 16/19.2px (1.2). A sampled paragraph is 14/16.8px; another recorded style is 16/28.8px (1.8). H1 28/33.6px, weight 500 (**2×** the 14px paragraph). Letter spacing is normal.
- **Layout:** 1360px-wide grid split 222 / 1033px with a computed 105px column gap; another area uses three 274px columns. Containers capped at 1580px and 1664px.
- **Color and composition:** #030026 on white (20.35:1), #2c2b2e body text, light gray #f4f5f6. Accents include red-orange #ed3c10 and blue #3972de. The screenshot shows a dense mix of image-led stories and a text news list.
- **Spacing and details:** Compact sections, often 16px top padding and 32px bottom margin. Kan is the most rounded site in the sample: 272 elements at 12px. Only one element has a subtle shadow. Several news cards use 12px backdrop blur.
- **RTL:** `<html lang="he" dir="rtl">`, with 17 additional RTL divs. 261 text elements align to `start`. CSS has 21 logical spacing declarations and 6 logical text alignments. Mixed Hebrew, Latin and numbers mostly rely on the browser's bidirectional algorithm; several mixed elements use `unicode-bidi: isolate`.

### 19. Tel Aviv Museum of Art — tamuseum.org.il/he/
- **Typography:** Greta, declared with fallbacks `GretaLangs, serif`. Body 18/24px (1.33); other text styles 18/27px (1.5) and 16/21px. No visible H1; the largest first-screen text is 56/56px, weight 500 (**3.11×** body). Exhibition text also appears at 36/38px and 36/40px, weight 500.
- **Layout:** Container maximum 1200px; content grids 1124px wide. Fractional widths are based on sevenths and thirds, producing both equal three-column rows and uneven rows such as 383 / 383 / 301px.
- **Color and composition:** #22242a on white (15.51:1), with inverted dark sections. A single red accent, #ff2c2c (and a lighter #ff5959), highlights parts of headlines. Red on white is only 3.72:1, so it is suitable only for large text.
- **Spacing and details:** Large square-cropped artwork and exhibition images sit beside bold headlines. Section headings have 1px #22242a bottom rules. 27 elements have hairlines. Only one rounded element (a circular close button); no shadows or gradients. Hover and keyboard focus turn text links red.
- **RTL:** `<html lang="he" dir="rtl">`. Mostly `text-align: start`. Uses a few logical properties (10) alongside many physical ones (502), plus explicit RTL overrides for lists. Event dates combine numeric dates and Hebrew weekdays with `unicode-bidi: isolate`. The skip link uses a left-pointing arrow.

### 20. אאא (AlefAlefAlef) — alefalefalef.co.il
- **Typography:** ploni, frank-re, ploni-tzar, and synopsis; Ivritacons for icons. The H1 is a tiny 10px logo-related element and is not the visual heading. Display text includes frank-re 34.56/38.02px weight 500, ploni 34.56/34.56px weight 700, and an H2 at 110.59/99.53px weight 700 (**2.38×** and **7.63×** relative to the 14.5px navigation). Other ploni text is 22.03/46.27px (2.1). CSS defines oldstyle and tabular figure utilities.
- **Layout:** Maximum container 1500px. Uneven flex rows, e.g. 105 / 603 / 454 / 140px and 105 / 602 / 344 / 248px, alternate with four equal 303px font categories.
- **Color and composition:** Warm near-black #2d2828 on white (14.53:1), off-white #f5f5f3 and cream #f7ebc5. Specimen blocks use red #ee4433, coral #ff7f62, blue #1a41de and peach. Typography itself is the main imagery.
- **Spacing and details:** A small 12px paragraph is 295px wide; a larger specimen paragraph is 473px. Navigation is mostly 14.5px. Radii are mainly 2px. Two inset shadows; no large enclosed boxes. Hairlines are translucent black.
- **RTL:** `<html lang="he-IL" dir="rtl">`. Alignments: 107 start, 50 center, 11 left, 8 right. No logical spacing declarations were found; the site uses 240 physical left/right margin or padding declarations. Mixed numbers generally use normal bidirectional text; one promotional heading contains an explicit Unicode RTL embedding control (U+202B). This older approach works for a fixed Hebrew layout but is less portable.

## Cross-site synthesis

### What the measurements show

1. **Typography is specific to the institution.** Nineteen of the 20 sites do not use Inter as their primary font. Most use custom or carefully chosen families. A single family can still be distinctive: MoMA contrasts weights 400 and 900, Vitra keeps weight 400 and changes size, and Are.na changes only weight at the same size.
2. **There is no universal type scale.** Visual heading-to-text ratios range from 1.0 (Are.na) and 1.25 (Rijksmuseum) through about 1.8–2.5 for newspapers, to 3.3 (MoMA) and 4.5 (Aeon). Display headings are usually tighter than body text.
3. **Flat surfaces dominate.** 10 of 20 sites have no computed box shadows on visible elements. 18 of 20 use at least some hairline borders. Editorial and museum images are predominantly square-cornered. Rounded shapes are concentrated on buttons, avatars and product controls.
4. **Color is assigned a job.** Main text is typically near-black on white or near-white on near-black, often above 12:1. Accent colors identify links, actions, sections or specimens. Artwork and photography provide much of the color. Klim and Aeon show that bold color can still be disciplined when applied as flat, purposeful fields.
5. **Density follows content.** News sites pack many stories into compact rows; museums and product sites use large images and generous pauses. Observed spacing ranges from 16–28px section padding on Kan and Haaretz to 96px on Stripe and 128px on Linear.
6. **Grids are shared structures with varied content.** Many sites use 12 columns, then combine them into unequal spans. Repeating equal columns is not inherently bad, but the stronger pages vary emphasis between lead and secondary content.
7. **Hebrew sites start from RTL.** All four set `lang` and `dir="rtl"` on the root and mostly use `text-align: start`. None of the recorded Hebrew text styles changed letter spacing. Hebrew headline leading is often tight; running text varies. Haaretz is the clearest example of logical CSS and explicit LTR isolation.

### Exceptions not to copy blindly

The sample is not uniformly minimal or perfectly accessible. Stripe uses a large gradient artwork; Apple uses centered tiles and pill buttons; Kan uses rounded cards and blurred overlays; Linear uses Inter. Smashing and Wikipedia have some very wide paragraphs. Several sites have low-contrast secondary text. The lesson is consistency and intent, not copying every detail.

### Translating this into anti-generic design

| Generic AI pattern | Observed craft alternative |
|---|---|
| Purple-to-blue gradient backgrounds and gradient text | Flat ink and paper colors; color from real imagery or solid brand fields (MoMA, Pentagram, Klim). |
| Glass panels on every surface | Hairlines, tonal changes and whitespace; blur, when present, is usually limited to a navigation bar or overlay. |
| Three identical icon-in-circle feature cards | A lead item plus secondary items, lists divided by rules, or a gallery of actual work. |
| Large radii on everything | Mostly square images and 0–4px corners in editorial, museum and studio sites; consistent pills only where they are part of the brand. |
| Light gray body text | Near-black primary text; reserve lighter gray for secondary information that still meets contrast requirements. |
| Inter for every project | Choose type according to subject and language; if using a common sans, control features, weights and scale as Linear does. |
| Every page opens with a centered headline, subtitle and two buttons | Choose an opening that fits the content: masthead, lead story, artwork, product, or a plain statement. Centering remains valid when it is a deliberate system, as on Apple. |

