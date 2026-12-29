# Soap Bros — brand guidelines

**Version 2.0 · 2026-12-29 · Soap Bros Platforms, from the Soap Bros game studio**

This is the one document that says how Soap Bros looks and sounds. It is written to be read by a person, pasted into an LLM, or imported into design software. Every value here is also in machine-readable form: [`tokens.json`](tokens.json) and [`tokens.css`](tokens.css). If this file and the tokens disagree, the tokens win; tell the owner.

**Using it with an LLM:** paste section 14, "Prompt block", at the top of the conversation, and attach `tokens.css`. **Using it in design software:** read `tokens.json` for values, load the fonts in section 5, place the logo files from `logo/`.

**What changed in 2.0:** the look now follows [soapbros.github.io](https://soapbros.github.io): one typeface, a cool mineral ground, near-black ink, 2 px rules and no shadows. The pixel fonts, the yellow buttons, the offset shadows and the stepped motion of version 1 are retired. The logo, the names, the voice and the client rules did not change.

---

## 1. Who we are

Soap Bros is a pixel game studio and the platform team behind it. The studio makes small, carefully made pixel games. **Soap Bros Platforms** builds cloud platforms as code: landing zones, delivery pipelines, data and AI platforms, and a developer portal.

The two halves share one personality: **calm and exact, with one playful mark.** The look is plain, quiet and easy to read. The work is careful, reviewed and honest about what has and has not been proven. The games are where the pixels live.

The mascot is a pixel rubber duck in a bubble bath. It is the logo.

## 2. The logo

| File | Use |
|---|---|
| `logo/soapbros-duck.jpg` (440 × 352) | The mark: duck, bubbles and foam. Page headers, documents, the sales pitch. |
| `logo/soapbros-logo-sheet.png` (1024 × 1024) | The full sheet: the mark, the stacked wordmark "SOAP BROS", and the badge "SOAP BROS · PIXEL GAME STUDIO · EST. 2026". Take wordmark and badge from here. |
| `favicons/` | favicon.ico, 16, 32, 48, 180 (Apple), 192 and 512 px PNGs, and an SVG wrapper, all cropped square on the duck. |

**Rules**

1. **Never redraw the logo.** No rebuilding it from rectangles, CSS or SVG, no emoji stand-in, no AI-generated copy, no "placeholder duck". If the file you need is missing or too small, ask for it.
2. Keep the duck on its own off-white tile (about `#EDECE7`). On a dark page, give the tile a 2 px outline in the line colour.
3. Do not recolour, crop, rotate, stretch, add effects or put it on a busy picture.
4. Clear space: at least the height of one bubble (about 12 % of the mark's height) on every side.
5. Minimum size: 32 px wide on screen. Below that, use the favicon.
6. Scale in whole steps where possible and set `image-rendering: pixelated` so the pixels stay crisp.
7. In running layouts the name is set as text: **SOAP BROS** in Inter 800, upper case, 0.08 em letter spacing, with "PLATFORMS" beside it in weight 500 for the platform business. The pixel wordmark and badge exist only as artwork on the logo sheet; do not reset them in a font.

## 3. Names

- The studio and brand: **Soap Bros**. Two words, capital S and B. Upper case "SOAP BROS" in the wordmark only.
- The platform business: **Soap Bros Platforms**.
- Internal tools carry **Berserk codenames**: godhand, void, slan, conrad, ubik, femto, behelit, godo, falconia, guts. They are codenames only. A new internal tool gets a Berserk name, confirmed by the owner.
- **Never show a codename to a client** unless the client chose it. Client builds carry the client's own names and look (section 11).

## 4. Colour

Colour is semantic. Every colour has one job; do not use a colour outside its job. The page is ground, ink and rules; there is no accent colour.

| Token | Light | Dark | Job |
|---|---|---|---|
| `ground` | `#DCE3E1` | `#121A19` | Page background |
| `surface` | `#FFFFFF` | `#1B2625` | Panels, cards, tables |
| `raised` | `#CFD8D6` | `#263433` | Table heads, code, quiet highlight |
| `ink` | `#14201F` | `#E4ECEA` | Text |
| `muted` | `#3F4E4C` | `#A9B8B5` | Secondary text |
| `line` | `#14201F` | `#B9C7C4` | Outlines and rules |
| `link` | `#0A5A6E` | `#6CC4DA` | Links, focus ring |
| `fill` | `#14201F` | `#E4ECEA` | The main action, and the one thing a picture is about |
| `on-fill` | `#DCE3E1` | `#121A19` | Text on fill |
| `ok` | `#1E7A45` | `#5FCF85` | Success text; on ground use it large or bold only |
| `warn` | `#8A5200` | `#E8A33D` | Warning text |
| `warn-bg` | `#F8E9CC` | `#3A2A12` | Panel behind a warning |
| `no` | `#B3261E` | `#F08A7A` | Error text |

The duck's yellow, orange and blue belong to the logo file. They are not used for buttons, text, panels or anything else.

### Cloud colours

Used only to label which cloud something belongs to. Never as status, never for decoration.

| Cloud | Hex | | Cloud | Hex |
|---|---|---|---|---|
| Azure | `#2F7FD6` | | STACKIT | `#8A63D2` |
| AWS | `#E08A1E` | | Huawei Cloud | `#C8102E` |
| Google Cloud | `#2F9E5B` | | Sakura Cloud | `#E86AA6` |
| Other | `#8C9099` | | | |

Always pair a cloud colour with the cloud's name in text. Colour alone is not enough.

### Contrast (WCAG 2.2, measured)

Body text must reach **4.5:1**, large text and UI outlines **3:1**.

| Pair | Light | Dark |
|---|---|---|
| ink on ground | 12.83 | 14.72 |
| ink on surface | 16.71 | 12.94 |
| ink on raised | 11.50 | 10.78 |
| muted on ground | 6.70 | 8.59 |
| muted on surface | 8.73 | 7.56 |
| muted on raised | 6.00 | 6.29 |
| link on ground | 5.96 | 8.88 |
| link on surface | 7.77 | 7.80 |
| on-fill on fill | 12.83 | 14.72 |
| ok on surface | 5.35 | 7.95 |
| ok on ground | 4.10 | 9.05 |
| warn on surface | 6.38 | 7.20 |
| warn on ground | 4.90 | 8.19 |
| warn on warn-bg | 5.32 | 6.40 |
| no on surface | 6.53 | 6.38 |
| no on ground | 5.01 | 7.26 |

Light `ok` on `ground` is below 4.5:1. Put small success text on `surface`.

## 5. Typography

One face, free, from Google Fonts: **Inter**.

```
https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap
```

| Role | Weight | Setting |
|---|---|---|
| Largest title | 800 | letter spacing -0.045 em, line height 0.92 |
| Headings | 700 | letter spacing -0.02 em, line height 1.1 |
| Lead line | 600 | letter spacing -0.015 em |
| Body | 400 | 16 px, line height 1.6 |
| Buttons | 600 | 15 px |
| Small labels | 700 | 11 to 12 px, upper case, letter spacing 0.12 to 0.14 em |

Headings are set in sentence case. Only small labels and the name are upper case. Keep running text to about 65 characters a line. Headings use balanced wrapping. Numbers that line up use tabular figures.

Code and terminal output use a fixed-width face so columns line up: `ui-monospace, "SF Mono", Menlo, monospace` on pages, IBM Plex Mono in rendered pictures of a terminal.

Fallback: `system-ui, -apple-system, "Segoe UI", sans-serif`. For Japanese, use a clean Gothic face such as Noto Sans JP beside Inter.

## 6. Shape and layout

- **Square corners.** Radius 0 everywhere.
- **2 px rules.** One outline weight for panels, buttons, inputs and tiles, in the `line` colour. 1 px lines inside tables.
- **Flat.** No shadows, gradients, blur or glow. Separate things with a rule, a surface or space.
- **Spacing** on a 4 px unit: 4, 8, 12, 16, 24, 32, 48, 64.
- **Layout.** Left-aligned. Maximum content width 1080 to 1280 px. Side gutter at least 16 px at every width. Nothing may scroll sideways except wide tables, diagrams and code, each in their own scroll box.
- **Do not use:** rounded corners, drop shadows, gradients, glassmorphism, centred-everything hero layouts, stock illustration, emoji as icons or markers, purple-to-blue washes.

## 7. Components

**Panel.** `surface` fill, 2 px outline.

**Primary button.** `fill` background, `on-fill` text in Inter 600, 15 px, padding 15 by 20 px, 2 px outline. Hover: the background goes transparent and the text turns `ink`.

**Secondary button.** Transparent with a 2 px outline. Hover: it takes the `fill` colours.

**Tile (a number and a label).** Panel with a large figure in Inter 800 and a small muted label. A cloud's tile has an 8 px bar on top in the cloud colour.

**Table.** Panel containing the table. Headers are small labels on `raised`. 1 px row lines. **Cells never wrap in data tables.** Long text ends in an ellipsis and shows in full on hover or in an info card.

**Info card.** A panel that opens from a small `i` button, with a title, the full text, tags and the main action. Closes with Esc or a click outside.

**Tag / chip.** 2 px outline, small label text. A quiet tag may sit on `raised`.

**Status.** A word and a colour, never colour alone: PASSED (`ok`), NOTE (`warn`), FAILED (`no`).

**Focus.** Every interactive element shows a visible 3 px `link` outline, 2 px away.

## 8. Motion

- Almost none. Colour may change over 120 ms on hover. Nothing bobs, blinks, floats or marches.
- **Respect reduced motion:** with `prefers-reduced-motion: reduce`, turn all transitions off.
- Nothing may be hidden until an animation reveals it. The page must be complete at rest.

## 9. Imagery and icons

- **Pixel art** is for the logo and the games. Do not use it as decoration on platform pages. Never upscale it with smoothing; scale by whole steps with `image-rendering: pixelated`.
- **UI icons:** simple outlined glyphs at 16 to 18 px in the text colour. Use one icon set per product.
- **Diagrams:** `surface` boxes with 2 px outlines, solid 2 px connectors with a filled arrowhead, names in Inter 700 and notes in `muted`. The one box the picture is about is solid `fill`. A dashed outline means "early" or "planned" and always has the word beside it. Draw what actually connects; do not decorate.
- **Tool logos** (OpenTofu, Kubernetes, and so on): see section 10.

## 10. Third-party tool logos

`tool-logos/` holds single-colour marks for the tools we use or plan to use.

- Use them only to say which tool something works with, at one height (20 px in text rows, 32 to 36 px in a toolbox grid), with the tool's name beside or under the mark.
- One mid-tone, `#6B778C`, so marks read on light and dark pages and never compete with the duck. On hover in a toolbox they may switch to `ink`.
- **No official mark on hand → write the name as text.** Never draw a stand-in. Currently text-only: Terragrunt, Terramate, STACKIT, Sakura Cloud, OPA, Checkov, cert-manager, External Secrets, Kyverno.
- Every page that shows them carries: *"All product names and logos belong to their owners. They are shown to say which tools we work with and do not imply endorsement."*
- Some owners publish rules for their marks. Check them before the marks go into anything sold or sent to a client.
- `tool-logos/index.json` lists each file with its source. Marks from Simple Icons are CC0; the trademarks stay with their owners.

## 11. Client work

The Soap Bros look is the **default**. A client's look is an **extra option**, and becomes their default only when the owner says so for that client.

For each client, ask for: square and wide logo (SVG or PNG, light and dark versions), brand colours as hex, colours to avoid, typefaces and proof that self-hosting is licensed, light or dark default, the name they use for the product, language, accessibility standard, and legal wording.

Rules for a client build:
- Use only colours and assets the client supplied, plus the status colours.
- Never redraw, trace, recolour or crop a client's logo. Ask for another file instead.
- No Soap Bros name, logo, codename or colour on a screen the client sees, unless they chose it.
- Keep every text and outline pair at or above the contrast ratios in section 4.
- Do not mix one client's names or assets into another client's work.

The portal implements all of this: see `godo/.claude/skills/portal-skin/SKILL.md` (private repository).

## 12. Voice

- **Plain and specific.** Short sentences. Numbers, units, names and dates, not adjectives.
- **Honest about proof.** Say what was checked and how: "validated offline", "rendered", "type-checked, not viewed". Never "works" or "deployed" for something that has not run. Show what is not done yet next to what is.
- **Friendly, not cute.** The game studio is playful; the platform copy is calm and exact. A joke belongs in a game, not in an error message.
- Active voice. A control says what it does ("Publish"). An error says what went wrong and how to fix it, without apologising.
- **Avoid:** mannered devices (asides in dashes, "not X but Y" framing, colon-then-reveal sentences), scare quotes around invented terms, stock phrases ("worth noting", "honest caveat"), hype, and emoji.
- **Bilingual.** English first. Japanese for the Japan and APAC audience: docs, onboarding and portal text in both where possible. Keep product and tool names in their original form.
- **Never claim endorsement** by a cloud, vendor or client.

## 13. Accessibility

- Text 4.5:1, large text and outlines 3:1 (section 4).
- Never use colour alone: pair it with a word, a shape or an icon.
- Visible focus on everything interactive; full keyboard operation.
- Respect reduced motion. Keep tap targets at least 32 px.
- Give every image alt text that says what it shows ("Soap Bros: a pixel rubber duck in a bubble bath").

## 14. Prompt block

Paste this at the top of a conversation with any LLM or image or UI tool, and attach `tokens.css`.

```text
You are designing for Soap Bros, a pixel game studio and its platform business
(Soap Bros Platforms). Follow these brand rules exactly. If a request conflicts
with them, say so and ask before breaking them.

LOOK: calm and exact, with one playful mark. The reference is soapbros.github.io.
- Colours (light): ground #DCE3E1, surface #FFFFFF, raised #CFD8D6, ink
  #14201F, muted #3F4E4C, line #14201F, link #0A5A6E, fill #14201F, on-fill
  #DCE3E1, ok #1E7A45, warn #8A5200, warn-bg #F8E9CC, no #B3261E.
- Colours (dark): ground #121A19, surface #1B2625, raised #263433, ink
  #E4ECEA, muted #A9B8B5, line #B9C7C4, link #6CC4DA, fill #E4ECEA, on-fill
  #121A19, ok #5FCF85, warn #E8A33D, warn-bg #3A2A12, no #F08A7A.
- There is no accent colour. The main action is solid ink (fill with on-fill
  text). The duck's yellow appears only in the logo file.
- Font: Inter for everything, from Google Fonts. Largest title 800 with tight
  letter spacing (-0.045em), headings 700, body 400 at 16px/1.6, small labels
  700, upper case, 0.14em. Code: ui-monospace.
- Square corners (radius 0). 2 px outlines. No shadows. 4 px spacing unit.
- Motion: colour changes on hover only. Honour reduced motion.
- No gradients, blur, glow, rounded corners, glassmorphism, emoji as icons,
  stock illustration, centred-everything heroes or purple-blue washes.
- Data tables never wrap: truncate with an ellipsis and show the rest on hover.
- Cloud colours (Azure #2F7FD6, AWS #E08A1E, Google Cloud #2F9E5B, STACKIT
  #8A63D2, Huawei #C8102E, Sakura #E86AA6) label clouds only, with the cloud's
  name beside them. Never use them for status.

LOGO: the pixel rubber duck in a bubble bath, from the supplied file. NEVER
redraw, recreate, recolour or approximate it, and never invent a substitute.
If you do not have the file, leave a clearly marked empty slot and ask for it.
Third-party tool logos are single-colour #6B778C marks from the supplied set;
if a mark is missing, write the tool's name as text instead of drawing one.

NAMES: the brand is "Soap Bros". Internal tools have Berserk codenames
(godhand, void, slan, conrad, ubik, femto, behelit, godo, falconia, guts).
Do not show a codename to a client unless they chose it.

VOICE: plain, specific, calm. Numbers and names, not adjectives. Say what was
checked and how ("validated offline", "type-checked, not viewed"); never say
something works or is deployed if it has not run. No hype, no emoji, no
mannered devices (dash asides, "not X but Y", colon reveals). English first;
Japanese where the audience needs it.

CLIENT WORK: the Soap Bros look is the default. A client's look is an extra
option built only from assets and colours the client supplied. Never redraw a
client's logo, and keep their screens free of Soap Bros names and colours
unless they asked for them.

ACCESSIBILITY: text at least 4.5:1, outlines and large text at least 3:1,
never colour alone, visible focus outlines (3 px, link colour), keyboard operable,
meaningful alt text.
```

## 15. Where things live

| What | Where |
|---|---|
| This guide | `brand/BRANDING.md` in the `SoapBros/.github` repository |
| Tokens | `brand/tokens.json`, `brand/tokens.css` |
| Logos and favicons | `brand/logo/`, `brand/favicons/` |
| Tool logos | `brand/tool-logos/` |
| Working rules for AI coding agents | `CLAUDE.md` in this repository |
| The live look | [soapbros.github.io](https://soapbros.github.io); the portal's default skin, "Strata" |

Change this guide in a pull request, update `tokens.json` and `tokens.css` in the same change, and bump the version at the top.
