# Sway Document Style Kit

This folder contains everything you need to create professional Sway-branded documents using Claude.

## How to use this (3 steps)

### Step 1: Start a Claude conversation

Open Claude (claude.ai, Claude Code, etc.) and upload or reference the files in this folder. The key file Claude needs is `CLAUDE.md` — it contains all the brand rules and instructions. You can also point Claude at `template.html` for the full working template, and at `example-sway-classroom-overview.html` for a finished example.

If using **claude.ai**: upload `CLAUDE.md`, `template.html`, and the example file at the start of your conversation.

If using **Claude Code**: just work from this directory — Claude will read the files automatically.

### Step 2: Tell Claude what you want

Be specific about:
- **What the document is** (e.g., "a 1-page overview of Sway Classroom for school principals")
- **The content** — provide the text, bullet points, stats, or a rough draft
- **How many pages** (1 or 2 is ideal for this format)
- **Any specific sections** you want (e.g., "include a stats row, a credentials section, and a call to action")

Example prompt:
> "Using the Sway document style kit, create a 1-page overview of Sway Classroom for school principals. Here's the content I want to include: [your content]. Use the template and brand guidelines in the style kit."

### Step 3: Generate the PDF

Claude will produce an HTML file. To turn it into a PDF:

**Easiest method (works for everyone):**
1. Save the HTML file Claude gives you (e.g., `my-document.html`)
2. Open it in **Google Chrome**
3. Press **Ctrl+P** (Windows) or **Cmd+P** (Mac)
4. Change "Destination" to **Save as PDF**
5. Set margins to **None** (the margins are built into the document)
6. Make sure "Background graphics" is **checked**
7. Click Save

**If you have Node.js/Puppeteer installed:**
Claude can generate the PDF directly using a command like:
```
node -e "import puppeteer from 'puppeteer'; ..."
```
Ask Claude to do this for you.

## What's in this folder

| File | Purpose |
|------|---------|
| `README.md` | This file — instructions for you |
| `CLAUDE.md` | Detailed instructions for Claude (brand specs, component library, layout rules) |
| `template.html` | A clean, commented HTML template with all CSS and placeholder content |
| `example-sway-classroom-overview.html` | A finished 2-page document as a reference |
| `assets/sway-classroom-logo.png` | Transparent Sway Classroom logo (speech bubble + pencil) |

## Tips

- The style works best for **1-2 page** documents (letter size)
- Always **check the PDF output** — if content spills onto an extra page, ask Claude to tighten the spacing
- For multi-page documents, ask Claude to ensure content **fills each page evenly** (no large gaps at the bottom)
- The Sway Classroom logo is already embedded in the template as base64 — no need to reference the PNG separately
