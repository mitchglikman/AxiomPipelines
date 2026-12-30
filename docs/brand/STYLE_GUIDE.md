# Axiom Pipelines style guide

This guide sets the look of axiompipelines.com. The values live in `css/axiom-brand.css`, and `docs/brand/reference.html` shows them on a sample page. If this guide and the stylesheet ever disagree, the stylesheet wins; then fix the guide.

## The idea

Axiom connects the separate parts of a small business so work flows through it as one system. The site shows that with one picture: pipes carry data into the parts of a business, and everything leaves through a single line.

The audience is medical and optometry practices, local shops and family-owned service businesses. The look is solid, warm and orderly.

Three rules carry most of it:

1. **Flat and solid.** No gradients, glows, glass effects or background grids.
2. **One color family.** Everything is oxblood, a tint of it, or a neutral.
3. **Light means the way forward.** On oxblood, blush marks the main button and the pipe where everything comes together.

## Color

### On oxblood (hero, menu, footer)

| Token | Hex | Use |
| --- | --- | --- |
| `--ax-oxblood` | `#55191D` | Background. The brand color. |
| `--ax-cream` | `#FBF4F1` | Text and icons |
| `--ax-blush` | `#F2CDC4` | Main button, "LLC" in the hero, footer links |
| `--ax-red-1` | `#6F292D` | Pipe 1 and its block |
| `--ax-red-2` | `#86393C` | Pipe 2 and its block, divider lines |
| `--ax-red-3` | `#9C4D4E` | Pipe 3 and its block |
| `--ax-red-4` | `#B56A68` | Pipe 4 and its block. Shapes only, never text. |

### On white (everything else)

| Token | Hex | Use |
| --- | --- | --- |
| `--ax-white` | `#FFFFFF` | Page and cards |
| `--ax-mist` | `#F8F9FB` | Every other section, to separate them |
| `--ax-oxblood` | `#55191D` | Headings |
| `--ax-text` | `#5C5052` | Body text |
| `--ax-ink` | `#2B1719` | Form labels and typed text |
| `--ax-brick` | `#9A3134` | Buttons, links and error messages |
| `--ax-brick-dark` | `#7F2529` | Button hover |
| `--ax-line` | `#E6DEDF` | Decorative dividers |
| `--ax-control` | `#8C7B7D` | Form field borders |

### Contrast

Normal text needs at least 4.5:1. Icons, field borders and large text need 3:1.

| Pair | Ratio | Allowed for |
| --- | --- | --- |
| Cream on oxblood | 12.5 | Any text |
| Blush on oxblood, or oxblood on blush | 9.3 | Any text |
| Oxblood on white | 13.6 | Any text |
| Body text on white | 7.7 | Any text |
| Body text on mist | 7.3 | Any text |
| White on brick | 7.3 | Any text |
| Brick on mist | 7.0 | Any text |
| Field border on white | 4.0 | Borders |
| Cream on red 4 | 3.7 | Icons only |
| Red 4 on oxblood | 3.4 | Shapes only |
| Brick on oxblood | 1.9 | **Never** |

Brick belongs on light backgrounds and blush belongs on oxblood. Never swap them.

**Retired:** charcoal, brown and copper or orange. Don't bring them back.

## Type

Inter throughout, which the site already uses. Weights: 400 body, 500 menu, 600 buttons and labels, 700 headings.

| Token | Size | Use |
| --- | --- | --- |
| `--ax-display` | 44–88px | "Axiom" in the hero |
| `--ax-display-2` | 36–72px | "Pipelines LLC" in the hero |
| `--ax-h2` | 30–40px | Section headings, centered |
| `--ax-h3` | 22px | Card and sub-section headings |
| `--ax-lead` | 18–24px | Hero tagline |
| `--ax-body` | 17px | Paragraphs, line height 1.75, up to about 62 characters wide |
| `--ax-small` | 15px | Labels and footer |

- Write headings as "Our Services", never in all capitals.
- Use one `h1` per page.
- Section headings stand alone. The short red underline is retired.

## Space and shape

- Space steps: 8, 16, 24, 32, 48, 64 and 96px (`--ax-s1` to `--ax-s7`). Sections get 96px above and below.
- Content is at most 1120px wide.
- Corners: 8px for fields, 12px for cards, full pill for buttons. Icon blocks round at about a fifth of their width.
- Cards use the one soft shadow, `--ax-shadow`. Nothing on oxblood has a shadow.

## The pipeline artwork

| File | Size | Use |
| --- | --- | --- |
| `images/hero/axiom-hero-desktop.webp` | 2880 × 1800 | Computers and sideways tablets |
| `images/hero/axiom-hero-phone.webp` | 1170 × 2532 | Phones and upright tablets |

**How to read it:** four pipes bring work in. Each feeds one part of the business: clients, scheduling, billing and messages. All four leave through one blush pipe.

- The artwork's background is exactly `#55191D`, the same as the page. Keep the two identical, or a seam will show.
- Never put a tint, overlay, gradient or curve on top of it.
- Never put text over the pipes.
- Use it once per page, in the hero. Don't repeat it as a pattern.
- Don't re-save the files as JPG. That shifts the red and shows a seam.

**Drawing something new in this style:**
- Pipes are solid with rounded right-angle bends. They never cross.
- Dots and dashes inside a pipe are data. They are blush in red pipes and `#A85A59` in blush pipes.
- A small collar marks where a pipe meets a block.
- A block is a rounded square in the same red as its pipe, with one cream icon.
- Pipes always lead somewhere. Don't use them as decoration.

## Icons

| File | Service |
| --- | --- |
| `images/icons/service-audit.svg` | Operating Architecture & Efficiency Audit |
| `images/icons/service-ecosystem.svg` | Integrated Digital Ecosystems |
| `images/icons/service-marketing.svg` | Marketing |
| `images/icons/service-capital.svg` | Strategic Capital Advisory |

- Show them at 72px. The colored block is part of the file.
- A new icon is one solid cream shape on a red block, simple enough to read at 48px.
- Never use emoji as icons. They look different on every device, and two on the current site are broken.
- When an icon sits beside its own heading, give it an empty `alt=""`.

## Components

| Component | Class | Rule |
| --- | --- | --- |
| Menu bar | `ax-nav` | Oxblood, no shadow, so it reads as one field with the hero |
| Hero | `ax-hero` | Text on the left; on phones, text above the pipes |
| Main button on oxblood | `ax-btn ax-btn--on-red` | Blush with oxblood text |
| Main button on white | `ax-btn` | Brick with white text |
| Section | `ax-section`, plus `ax-section--mist` | Alternate white and mist |
| Service card | `ax-card` | Icon, heading, short paragraph |
| Form | `ax-form`, `ax-field` | Labels always visible above the field |
| Error message | `ax-field__error` | Say what to fix. The brand is red, so color alone won't read as an error. |
| Footer | `ax-footer` | Oxblood, cream text, blush links |

Every link, button and field keeps its visible focus outline.

## Words

- Name the task in the customer's terms: "patient intake", "back-office billing", "front desk".
- Lead with what the owner gets, then how it works.
- Explain any abbreviation the first time, or leave it out.
- Buttons say what happens: "Book Consultation", not "Learn more".
- Tagline, exactly: **Big Agency Expertise. Small Business Soul.**

## Still missing

- **Logo.** No logo file loads on the live site, so this guide has no logo rules yet. Until one exists, set the name in Inter Bold.
- **Photography.** The one photo on the site is a broken image, so no photo style is set.
