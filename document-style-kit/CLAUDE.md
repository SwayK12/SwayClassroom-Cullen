# Sway Document Style Kit — Instructions for Claude

You are creating a professional, print-ready HTML document that will be converted to a PDF. Follow these specifications exactly.

## Overview

Sway documents are clean, modern, information-dense one- or two-page documents designed for print (US Letter, 8.5" x 11"). They use a consistent visual system: Roboto fonts, a purple/lavender color palette, gradient info boxes, and structured layouts with section headers, stat cards, and callout blocks.

The HTML file must be **self-contained** (all CSS inline in a `<style>` block, all images as base64 data URIs, fonts loaded from Google Fonts). The `@page` CSS rule controls print margins — no browser margins should be applied.

## Brand Colors

| Name | Hex | Usage |
|------|-----|-------|
| **Text** | `#2c3e50` | Body text, headings |
| **Brand Purple (dark)** | `#23004D` | Links, accent dots, taglines, stat numbers, callout borders |
| **Lavender border** | `#e8e4f0` | Section dividers, header border, h2 underlines |
| **Box gradient start** | `#f8f6fc` | Info box / stat card background (top-left) |
| **Box gradient end** | `#f0ecf7` | Info box / stat card background (bottom-right) |
| **Box border** | `#e0dce8` | Info box / stat card / subject card border |
| **Muted text** | `#5a6a7e` | Footnotes, attributions, stat labels, example questions |
| **Header gradient** | `#eee8f5` → `#f4f0fa` → `#ffffff` | Top-down gradient on the page header |
| **Icon fill** | `#434343` | Logo outline color (used in the SVG logo) |
| **Icon fill (light)** | `#C8E3F5` | Logo bubble fill (light blue) |

## Typography

| Element | Font | Size | Weight | Other |
|---------|------|------|--------|-------|
| Body | Roboto | 8.5pt | 400 | line-height: 1.52 |
| Page title (h1) | Roboto | 21pt | 700 | letter-spacing: -0.02em |
| Tagline | Roboto Mono | 7.2pt | 500 | uppercase, letter-spacing: 0.25em, color: #23004D |
| Section header (h2) | Roboto | 10pt | 700 | uppercase, letter-spacing: 0.05em, 2px lavender underline |
| Info box title | Roboto | 8.75pt | 700 | color: #2c3e50 |
| Info box body | Roboto | 8pt | 400 | line-height: 1.43 |
| Subject card title | Roboto | 8pt | 700 | — |
| Subject card body | Roboto | 7.5pt | 400 | line-height: 1.42 |
| Subject card examples | Roboto | 7pt | 400 | italic, color: #5a6a7e |
| Stat number | Roboto | 17pt | 700 | color: #23004D |
| Stat label | Roboto | 6.75pt | 400 | color: #5a6a7e |
| Callout | Roboto | 7.75pt | 400 | line-height: 1.44 |
| Credentials | Roboto | 7.5pt | 400 | line-height: 1.45 |
| CTA text | Roboto | 8.75pt | 400 | centered |
| Footer | Roboto | 6.75pt | 400 | italic, color: #5a6a7e, centered |

## Page Setup

```css
@page {
    size: letter;
    margin: 0.42in 0.58in 0.3in 0.58in;
}
```

This gives a content area of approximately 7.34" wide x 10.28" tall per page.

## Component Library

### 1. Page Header
Centered, with a top-down lavender gradient background and a 2px lavender bottom border. Contains the logo (30x30px), title, and tagline. The logo and title sit in a flex row with a 9px gap.

### 2. Page 2 Continuation Bar
A thin centered bar with a small tagline in Roboto Mono. Used at the top of page 2+ to maintain brand continuity. Much smaller than the main header.

### 3. Section Header (h2)
Uppercase, 10pt bold, with a 2px lavender underline. 3px bottom padding, 8px bottom margin.

### 4. Info Box (side-by-side pairs)
Used for presenting two parallel topics (e.g., "Safety" | "Easy Setup"). Displayed in a 2-column CSS grid with 11px gap. Each box has:
- Lavender gradient background
- 1px border (#e0dce8), 8px border-radius
- 10-12px padding
- Title in 8.75pt bold
- Bulleted list with 4px purple dots

### 5. Subject Area Card
Compact cards for listing topics/subjects. Typically arranged in a 3+2 grid (3 across top row, 2 across bottom). Each has:
- Lavender gradient background, 7px border-radius
- Title with optional small SVG icon (13x13px, opacity 0.55)
- Brief description
- Italic example questions in muted text

### 6. Stat Card Row
A row of 3-5 stat cards in a CSS grid. Each card has:
- Large number (17pt bold, color: #23004D)
- Small label below (6.75pt, muted)
- Lavender gradient background, 8px border-radius
- Centered text

### 7. Callout Block
A highlight block for important evidence or quotes. Has:
- 3px solid left border in #23004D
- Lavender gradient background
- Right-side border-radius (0 7px 7px 0)
- Smaller text (7.75pt)
- Optional footnote line in italic muted text

### 8. Credentials List
A compact bulleted list for awards, grants, press coverage. Uses 7.5pt text with tight 1px margins between items. Each item typically has a bold linked title followed by a dash and description.

### 9. CTA Section
Centered text block separated from content above by a 2px lavender top border. Contains a call-to-action line and contact information.

### 10. Footer
Small italic muted text, centered. Contains attribution/credit line.

## Bullet Point Style

All bulleted lists in info boxes use custom CSS dots (not native list-style). The dots are:
- 4px diameter circles
- Color: #23004D
- Positioned absolutely, 10px left padding on the list item
- Top offset: 4.5px

## Links

All links use color: #23004D with underline (text-underline-offset: 1.5px). No color change on hover in print.

## Multi-Page Layout Rules

1. **Page breaks**: Use `page-break-after: always` on a wrapper div around page 1 content.
2. **Fill each page evenly**: Adjust margins and padding between sections so content is distributed across the full page height. Avoid large empty areas at the bottom of any page.
3. **Density**: Content should feel information-dense but not cramped. The reference documents pack a lot into each page using small font sizes and tight spacing, but with enough whitespace between sections to feel organized.
4. **If content overflows**: Tighten section margins (especially between h2 headers and the content below), reduce padding on info boxes, or trim text. Never go below 7pt for any text.
5. **If there's too much empty space**: Increase margins between sections, increase stat card padding, add more vertical space before the CTA section.

## PDF Generation

### Method 1: Browser (for non-technical users)
1. Open the HTML file in Google Chrome
2. Press Cmd+P (Mac) or Ctrl+P (Windows)
3. Set Destination to "Save as PDF"
4. Set Margins to "None"
5. Check "Background graphics"
6. Save

### Method 2: Puppeteer (if Node.js is available)
```javascript
import puppeteer from 'puppeteer';
const browser = await puppeteer.launch({ headless: true });
const page = await browser.newPage();
await page.goto('file:///path/to/document.html', { waitUntil: 'networkidle0', timeout: 30000 });
await page.pdf({
  path: 'output.pdf',
  format: 'Letter',
  printBackground: true,
  margin: { top: '0', right: '0', bottom: '0', left: '0' }
});
await browser.close();
```

Run from the SwayDocs repo root (where `node_modules/puppeteer` is installed):
```bash
cd /path/to/SwayDocs && node -e "..."
```

## Logo

The Sway Classroom logo (speech bubble with pencil icon) is available as a **scalable SVG** at `assets/sway-classroom-logo.svg` — use this as the primary source. It is also embedded in the template as a base64 PNG data URI at 30x30px for convenience. PNG versions at various sizes are in the repo root (logo.png, favicon-192.png, etc.).

The SVG logo uses colors `#313236` (dark gray outline/pencil) and `#bfe1f4` (light blue bubble fill). When embedding in HTML documents, either reference the SVG directly or use the base64 PNG already in the template.

If you need the **Sway College logo** instead (speech bubble with graduation cap), it is an inline SVG — see the `sway-overview-2026.html` file in the main SwayDocs repo for its source.

## Page-Fitting Workflow

Getting content to fit exactly on 1 or 2 pages is the most common iteration needed. Follow this process:

1. **Write all the content first**, then generate the PDF.
2. **If content overflows to an extra page** (e.g., 3 pages when you wanted 2):
   - Tighten margins between sections (reduce `margin-top` and `margin-bottom` on h2 elements, info boxes, stat rows)
   - Reduce info-box padding (e.g., `padding: 9px 12px` instead of `10px 12px`)
   - Reduce stat-card padding
   - Reduce the page2-bar padding and margin
   - Reduce CTA and footer margins
   - As a last resort, trim text or reduce font sizes slightly (never below 7pt)
3. **If there's too much empty space at the bottom of a page**:
   - Increase margins between sections
   - Increase stat-card padding and font size
   - Increase CTA margin-top
   - Add more space before/after info-box grids
4. **Target spacing values for a well-filled page 2** (approximate):
   - page2-bar: `padding: 4-8px`, `margin-bottom: 13-20px`
   - box-grid margin: `7-14px 0 12-32px 0`
   - stat-row margin: `8-14px 0 10-26px 0`
   - stat-card padding: `12-20px 5px 10-18px 5px`
   - CTA margin-top: `10-30px`
   - footer margin-top: `3-12px`

The key principle: distribute whitespace **evenly** across the page rather than letting it accumulate at the bottom.

## Important Naming Convention

HTML source files that should NOT be sent directly to partners are prefixed with `DO-NOT-SEND-HTML-SOURCE_`. Only the generated PDF should be shared externally.

## Tone & Writing Style

Sway documents are written in an academic-but-accessible tone. They are:
- **Information-dense** — every sentence earns its place
- **Evidence-driven** — specific numbers, study sizes, and sources
- **Not salesy** — understated confidence, not marketing copy
- **Precise** — specific claims with data, not vague assertions

Bold is used for key phrases and statistics. Italic is used for emphasis and example questions. Links use the brand purple color.

## Reference Files

- `template.html` — A clean starting template with all CSS and placeholder content showing every component type
- `example-sway-classroom-overview.html` — The finished Sway Classroom overview (2 pages) as a complete reference for tone, layout, density, and how to balance content across pages
