# awesome-design-md checked against measured websites

Checked 29 December 2026 (Asia/Jerusalem).

## Verdict

The format is useful; the contents are not reliable enough to use without checking. Accuracy differs sharply by brand. **Apple** is mostly exact for typography and core colors, less so for spacing. **Stripe** has very accurate typography tokens and brand purple, but assigns some values to the wrong roles and misdescribes buttons. **Linear** captures the dark palette and several neutral colors, but its fonts, heading scale, and primary buttons differ substantially from the current homepage. Adopt the structure, not the brand identities.

## Repository

- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md), commit `990a5dcc995de6690a4af28ad65c2cad0b2eb475` (21 December 2026, 17:13 Asia/Jerusalem). MIT license.
- **148,344 stars** on 29 December 2026, read from the GitHub repository page (the API returned 403).
- 134 `DESIGN.md` files. The only overlaps with our 20 sites are **Stripe, Linear, and Apple**. The repository is mostly technology and consumer brands.
- The README says the files are "extracted from real websites" and that tokens "represent publicly visible CSS values." It does not describe the extraction method or tooling. Each brand file lists source pages but gives no capture date. The files follow the Stitch DESIGN.md format with extensions. The repository promotes getdesign.md, including a Pro offering, and asks users to report wrong values.
- Each brand README says details have moved to getdesign.md; the three `DESIGN.md` files are still present in the repository.

## Method and limits

Compared with our existing homepage measurements from 28 December 2026, collected at 1440 × 1000 with a limited check at 390 × 844 (`../research-20-sites.md`, `../evidence/*.json`, and the matching screenshots). The saved evidence was enough for the main fields, so the inspection was not rerun.

The repository files describe several pages per brand, while our data covers the homepages. A value missing from our data may exist on another page, in a hover state, or outside the top values our extractor saved. Missing values are therefore marked **not verifiable**, not false. We cannot tell whether a mismatch comes from an outdated capture or an incorrect extraction, because the files are undated.

Notation: `size/line-height`. **Match** = the same value in the same or a compatible role; **close** = similar values or the right direction with small differences; **mismatch** = contradicts an observed value or its role; **not verifiable** = our evidence does not settle it.

## Stripe

| Field | awesome-design-md | Our measurement | Result |
|---|---|---|---|
| Fonts | `sohne-var, 'SF Pro Display', system-ui, …`; `ss01`; tabular figures | `sohne-var, "SF Pro Display", sans-serif`; `ss01`; CSS defines tabular figures | **Match** |
| Large headings | 48px, 300, line-height 1.15, −0.96px; 56px, 300, 1.03, −1.4px; 32px, 300, 1.1, −0.64px | H1 48/55.2px, 300, −0.96px; H2 56/57.68px, 300, −1.4px; H2 32/35.2px, 300, −0.64px | **Match** |
| Heading roles | 56px = hero headline; 48px = section opener | Hero H1 is 48px; 56px appears on a lower H2 | **Mismatch** |
| Body and other text | 16px, 300, 1.4; 22px, 300, 1.1, −0.22px (pricing tier name); default body is 15px | Most text 16/22.4px, 300; second most common 22/24.2px, 300, −0.22px; body element itself 16px/normal, 400 | **Match** for 16px and 22px values (22px role not verified); **mismatch** for recommending 15px as default |
| Accent and white background | #533afd on actions; #ffffff canvas | #533afd links and actions; #ffffff | **Match** |
| Main text | #0d253d, "universal body text color" | Main dark text #061b31 | **Close** in hue, different value |
| Secondary text | #64748d helper text; #273951 secondary | #64748d and #50617a are the two most frequent text colors | **Match** for #64748d; #273951 **not verifiable** |
| Alternate surfaces | Soft #f6f9fc; dark dashboard #1c1e54 | Pale #f8fafd; dark section #0d1738 | Soft: **close**. Dark: **mismatch** for the observed dark section |
| Borders | 1px #e3e8ee | 1px, mostly #d6d9fc, #b9b9f9, #e5edf5 | Thickness **match**; colors **not verifiable** |
| Buttons and radii | "Pill-shaped buttons … All buttons"; 9999px; small radii 4, 6, 8px | All 79 recorded nonzero radii are 4px (50), 6px (22), 8px (4), 2px (2), and one asymmetric 6px. Sampled buttons use 4px. Screenshot shows rectangular CTAs with small corners | Small scale: **match** for 4/6/8px. Buttons: **mismatch** |
| 12px, 16px, cream and other secondary colors | Listed as card radii, #f5e9d4 cream band, etc. | Not present in saved homepage data | **Not verifiable** |
| Shadows | Card lift `rgba(0,55,112,0.08) 0 1px 3px`; floating-panel shadows | No computed box shadows on visible elements (0) | **Mismatch** for the observed homepage; other pages/states unknown |
| Spacing | Section padding 64–96px, tending to 96px; base unit 8px | Section padding 96px and 80px; horizontal 16px; grid column gaps usually 16px | **Match** |
| Container and grid | ~1200px marketing container | 1266px max-width container, 1232px inner 12-column grid | **Close** (approximate figure, 66px below the outer container) |
| Mobile heading | Mobile (<768px): display drops 56 → 36px | 390px: H1 34/35.02px | **Close** |
| Hero graphic | Gradient backdrop; the description calls it a pastel gradient mesh | Large multicolor orange, pink, and blue ribbon graphic | **Close** in principle |

## Linear

| Field | awesome-design-md | Our measurement | Result |
|---|---|---|---|
| Fonts | Custom "Linear Display", "Linear Text", "Linear Mono"; Inter suggested only as a substitute | "Inter Variable" and "Berkeley Mono"; `cv01`, `ss03` | **Mismatch** |
| Heading scale | Largest hero 80px, 600, 1.05, −3px; section openers 56px, 600, 1.10 | H1 44/44px, 590, −0.44px; H2 32/40px, 590, −0.16px | **Mismatch** |
| Weights | Mostly 400, 500, 600 | 400, 510, 590 predominate | **Close** in hierarchy, different variable-font values |
| Body | 16px, 400, 1.50, −0.05px | Body 16/24px, 400, letter-spacing normal | Size and line-height **match**; tracking **close** |
| Lead text | 18px, 400, 1.50 (27px) | Most frequent style 18/28px, 400 | **Close** |
| Other frequent text | No 15px token | 15/24px is very frequent | **Mismatch** (omission) |
| Background | #010102 | Visible content sits on #08090a (the root body element records white) | **Close** visually; exact value differs |
| Text and surfaces | Ink #f7f8f8; muted #d0d6e0; subtle #8a8f98; tertiary #62666d; surface-1 #0f1011; hairline #23252a | Same colors recorded | **Match** |
| Accent | #5e6ad2 lavender, primary CTA; hover #828fff | #828fff appears in text colors; #5e6ad2 not recorded. Screenshot shows a light gray/white "Get started" pill and white "Sign up" pill | Accent **not verifiable**; primary CTA color **not verifiable** by computed style |
| Radii | 4, 6, 8, 12, 16, 24px, pills; all buttons 8px; "Don't pill-round CTAs" | 9999px (51), 6px (23), 8px (19), 20px (9), 4px (8), and others | Radius scale mostly **match**. Button rule **mismatch**: homepage CTAs are pills |
| Shadows | Depth from surfaces and hairlines; subtle white edge highlight; resists drop shadows | 29 elements with box shadows, mostly 1px rings and inset white highlights; some subtle layered shadows | **Close** |
| Section spacing | 96px | 128px on five recorded sections | **Mismatch** |
| Other spacing | 4px base; 1px hairlines | Several recorded gaps fit (32, 40, 64px); joined panels use 1px gaps | **Close** |
| Container | Around 1280px; card grids 3-up | Repeated 1344px grids; also 1320px; one heading max-width 1250px. Grids include 2, 3, and 4 columns | **Close**; 3-column grids **match** |
| Light surfaces | "Don't ship a light-mode marketing page." Light mode omitted because marketing site has no light theme | One paragraph is #08090a on #f7f8f8; white backgrounds are also recorded | **Close** (mostly dark, with at least one light passage); broader theme claim **not verifiable** |
| Mobile heading | 80px → ~36px in the breakpoint table; 80px → 40px under collapsing strategy | 390px: H1 24/31.92px | **Mismatch** |

## Apple

| Field | awesome-design-md | Our measurement | Result |
|---|---|---|---|
| Fonts | SF Pro Display and SF Pro Text | SF Pro Display and SF Pro Text | **Match** |
| Hero | 56px, 600, 1.07, −0.28px | iPhone H2 56/60px, 600, −0.28px | **Match** |
| Other headings and leads | 40px, 600, 1.10; 28px, 400, 1.14, +0.196px | 40/44px, 600, normal tracking; 28/32px, 400, +0.196px | **Match** |
| Body | 17px, 400, 1.47, −0.374px | Body 17/25px, 400, −0.374px | **Match** |
| 21px tagline | 21px, 600, 1.19, +0.231px | 21/25px, +0.231px, at weights 400 (most) and 700 | Size, line-height, tracking **match**; observed weights differ (**close**) |
| Navigation type | 12px, 400, line-height 1.0, −0.12px | 13 nav items 12/12px, 400; 64 nav items 12/16.0005px | **Close** |
| Main colors | #1d1d1f text; #ffffff and #f5f5f7; #000000; #fafafc | All recorded | **Match** |
| Accents | #0066cc; #2997ff on dark; focus #0071e3 | Same colors recorded; focus outline #0071e3 | **Match** |
| Text on dark | #ffffff | Dark-tile description #f5f5f7; white text also occurs elsewhere | **Close** |
| Other dark tile colors | #272729, #2a2a2c, #252527 | Not recorded | **Not verifiable** |
| Radii | Pills 9999px; 8px dark utility buttons; 11px white capsules | 980px (34), 999px (1), 8px (1), 11px (1), 50% | **Match** in appearance for pills; exact for 8px and 11px |
| Dark button padding | 8px × 15px | Region banner "Continue": dark #1d1d1f, 8px radius, padding 8px 15px | **Match** |
| Shadows | UI flat; one drop shadow on product imagery | No computed box shadows (0) | UI **match**; baked-in image shadows **not verifiable** |
| Backdrop blur | `saturate(180%) blur(20px)`, described for sub-nav | Global navigation: `saturate(1.8) blur(20px)` | Value **match**; assigned component differs somewhat |
| Global navigation appearance | Black bar, white text | Screenshot shows a light translucent bar with dark text | **Mismatch** for the captured homepage (may vary by context) |
| Section spacing | 80px; at least 64px above each tile headline | Tile wrappers 53px top / 60px bottom, or 56px / 63px | **Mismatch** |
| Layout and container | Full-bleed homepage tiles; occasional 2-column tiles; ~980px and ~1440px on other pages | Full-width 1440px hero; two 702px columns with 12px gap; footer 980px; global nav 1024px | **Match** for homepage layout; other page widths **not verifiable** |
| Mobile heading | At ≤419px, hero drops to 28px | 390px: iPhone heading 32/36px | **Close** / differs by 4px |

## Internal inconsistencies and quality problems

- The Stripe file's name and opening description repeatedly call the brand **"Stripi"** (for example, `Stripi-Inspired-design-analysis`), although the tables also use "Stripe".
- Apple's principles say every headline from 17px up has negative tracking and that tracking is never used at 12px or below. Its own tokens give several positive or zero values (28px +0.196px, 40px 0) and negative tracking at 12px (−0.12px), the latter agreeing with our measurement. It also says weight 700 is used for a tagline whose token is 600.
- Stripe calls buttons "tight-radius pills". Linear's responsive table and collapsing strategy give different mobile heading sizes.
- All three files recommend Inter as the open-source substitute, which would make distinct brands more alike.
- None of the three files covers Hebrew or RTL layout.
- Descriptive prose often turns an observation into an absolute rule ("always", "all buttons", "never", "non-negotiable").

## What is worth adopting into Web Design Craft

The current skill asks for a short design brief and design tokens before building. A concise per-project `DESIGN.md` would make that step reusable across bots. The files here are long (about 24–37 KB each); a project file should be shorter and contain only what the project needs.

Worth adopting:

1. **Named semantic tokens with roles.** Colors by function (canvas, text, muted text, accent, border), typography as a complete set (family, size, weight, line-height, tracking, OpenType features), and named radii and spacing.
2. **Component recipes.** Each real component lists which tokens it uses and its states (default, hover, focus, disabled).
3. **Separate layout and depth sections.** Grid, container, section rhythm, and how surfaces are separated.
4. **Project-specific do's and don'ts.** Concrete guardrails that say what makes this project itself.
5. **Responsive rules and known gaps.** Explicit mobile behavior, plus an honest list of what has not been designed or checked.

Proposed template:

```markdown
# DESIGN.md — <project>

## Sources
- Date, author, pages or references, viewport sizes.
- Mark each decision: measured / existing brand guideline / new decision.

## Subject and direction
- Audience, real content, priority of information, distinctive idea.
- Language and direction: lang, dir, Hebrew fonts, mixed-direction text.

## Tokens
| Role | Value | Used for |
|---|---|---|
| color.canvas / color.text / color.accent | … | … |
| type.display / type.heading / type.body / type.meta | family, size, weight, line-height, tracking | … |
| spacing / radius / border / shadow | … | … |

## Layout
- Grid, container width, reading width, section rhythm, composition.

## Components
- Only the components this project uses, with their interaction and focus states.

## Imagery and motion
- …

## Responsive behavior
- What changes at each chosen breakpoint.

## Do, don't, and open questions
- …

## Verification
- Rendered screenshots and computed values checked at desktop and mobile; date.
```

## Risks

- **Copying identity.** The README tells users to ask an agent to "build me a page that looks like this." The MIT license covers the repository material; the README itself says the maintainers do not claim ownership of any site's visual identity. Use these files as references for documenting decisions. Derive a project's look from its own subject, or follow the client's existing brand.
- **Outdated or unsupported values.** Undated files mix precise measurements with descriptive generalizations. Do not assume a precise-looking number was measured. Record dates and sources, and recheck against the rendered page.
- **False precision about roles.** Stripe shows that individually correct values can still be assigned to the wrong element.
- **Homogenization.** Widely copied brand files and the same fallback font produce a new generic style.
- **Missing localization.** Any adopted template needs the existing skill's Hebrew and RTL rules.

The shared Web Design Craft skill was not changed during this check.
