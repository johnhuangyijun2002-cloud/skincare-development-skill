# skincare-dev

A personal Claude skill for cosmetic and skincare product development workflows.

## What it does

This skill assists with four stages of product development:

1. **Formula Development** — design new formulas from concept to draft table (gel systems, emulsions, essences). Covers functional system selection, active ingredient loading, preservative system rationale, and pH targeting.

2. **Inventory Cross-Reference** — compare a formula's ingredient list against lab inventory (Google Sheets), classify each ingredient as confirmed / unconfirmed / missing, and output a purchase list with INCI names and Korean supplier search terms.

3. **Formula Document Maintenance** — create and update HTML formula documents following a consistent design system (color coding, component library, print-ready CSS for A4).

4. **File & Project Organization** — rename and number project files following lab conventions (PowerShell-based, Windows).

## File structure

```
skincare-dev/
├── SKILL.md                          # Skill definition and workflow instructions
└── references/
    ├── formulation_methodology.md    # Gel systems, preservatives, pH, stock solution calc
    ├── lab_context.md                # Inventory sheet ID, file conventions, supplier search
    └── document_template.md          # HTML design system, CSS, component library, print styles
```

## Installation

1. Copy the `skincare-dev` folder into your Claude skills directory
2. Register it in `manifest.json` with `"skillId": "skincare-dev"` and `"enabled": true`
3. Restart Claude

## Trigger examples

- "I want develop a serum" → formula development
- "I want check inventory" → inventory cross-reference
- "Give me a formula document" → HTML formula document
- "organization those files" → file organization

## Output language

All generated documents (formula tables, purchase lists, HTML files) are written in **English and Korean** by default. Conversation language follows the user's preference.

## Notes

- HTML formula documents include `@media print` CSS optimized for A4
- Inventory Google Sheets access requires the Google Sheets MCP to be connected
- File renaming uses PowerShell `Rename-Item` (Windows only)
