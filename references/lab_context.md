# Lab Context Reference

## Lab Inventory

**Google Sheets ID:** `1p32vGV9KCJ11fWjNhjvtHfGlgnzQ60RsIFmwZeRU97U`

Access via Google Sheets MCP. If unavailable, ask user to paste the relevant content.

Lookup tips:
- Search by both INCI English name and Korean common name
- N-section has unnamed entry (100g, LANZA, India, EXP 2027-09, anti-aging) — likely Niacinamide, needs physical check
- Some entries use Korean phonetic spelling

---

## Working Directory

Do not hardcode a path. Ask: "Which folder are we working in?" if not specified.

Typical structure:
```
{root}/
  {NN}_{project_name}/
    {NN}_{filename}.{ext}
```

---

## File & Naming Conventions

Project folders: `{NN}_{name}` — e.g., `18_松针serum`, `16_aurora serum`

Files within project (logical order):
- `01_` concept outline / mood board
- `02_` concept deck (pptx)
- `03_` system diagrams (svg)
- `04_` comparison diagrams (svg)
- `05_` formula document (html)

Formula HTML: `{product_short}_formula.html`

---

## Tooling (Windows)

- Renaming: PowerShell `Rename-Item` (not Bash)
- Directory listing: `Get-ChildItem` + `Sort-Object LastWriteTime`
- Google Sheets: use MCP tool if available

---

## Korean Supplier Search Format

For each purchase list item include:
1. INCI name (English)
2. Korean name (한국어명) for domestic suppliers (Cosmoway, KCI, etc.)
3. CAS number if known

Example: Pinus densiflora Leaf Extract / 솔잎 추출물 (also: 소나무잎 추출물)

---

## Product Line History

AM/PM dual serum series:
- AM: Hibiscus Aurora Serum — complete
- PM: Pine Needle Water-Gel Serum — in development as of 2026-06
