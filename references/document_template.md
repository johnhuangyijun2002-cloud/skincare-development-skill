# Formula Document Template

Load this file before creating or editing any formula HTML.
Follow the design system exactly — do not invent new colors or components.

---

## Color Tokens

| Role | Text | Background |
|---|---|---|
| Hero / brand ingredient | `#0F6E56` | — |
| Gel / structural system | `#185FA5` | `#E6F1FB` |
| New / active ingredient | `#3C3489` | `#EEEDFE` |
| Removed / deleted | `#A32D2D` | `#FCEBEB` |
| Warning / critical note | `#92400E` | `#FFFBEB` |
| Section / page heading | `#1B4332` | — |
| Muted sub-text | `#6B7280` | — |
| Body text | `#1C1C1C` | — |
| Border | `#E5E7EB` 0.5px | — |
| Page background | — | `#F8FBF9` |
| Panel / card | — | `#fff`, radius 12px |

---

## Inline Status Tags

```html
<span class="tag tag-optional">optional</span>    <!-- gray -->
<span class="tag tag-sub">substitution</span>      <!-- amber -->
<span class="tag tag-del">removed</span>           <!-- red -->
```

---

## Formula Table Structure (5 columns)

Ingredient / 성분 | INCI Name | Role / 역할 | % (w/w) | g / Ng

```html
<tr class="section-row"><td colspan="5">Section name</td></tr>

<tr class="row-hero">   <!-- green -->
<tr class="row-gel">    <!-- blue -->
<tr class="row-active"> <!-- purple -->
<tr>                    <!-- default -->

<!-- Ingredient cell -->
<td>
  <div class="td-name">Name <span class="tag tag-optional">optional</span></div>
  <div class="td-sub">Process note or alternative</div>
</td>

<!-- Yellow warning row -->
<tr><td colspan="5" class="warn-cell">⚠ <strong>Title:</strong> explanation</td></tr>

<!-- Total row -->
<tr class="total-row">
  <td colspan="3"><strong>Total</strong></td>
  <td class="td-pct"><strong>100%</strong></td>
  <td class="td-pct"><strong>100 g</strong></td>
</tr>
```

---

## Functional System Cards (gel-grid)

```html
<div class="gel-grid">
  <div class="gel-card">
    <div class="gel-card-head">
      <div class="fn">ROLE · Function</div>
      <div class="nm">Ingredient Name</div>
    </div>
    <div class="gel-card-body">
      <div class="pct">1.0–1.5%</div>
      <div class="desc">What this ingredient contributes.</div>
    </div>
  </div>
</div>
```

---

## Note / Warning Boxes

```html
<!-- Process note (white card) -->
<div class="gel-note-card">
  <h5>⚠ Title</h5>
  <p>Details.</p>
</div>

<!-- General notes (gray box) -->
<div class="note-box">
  <h4>Formulation notes / 제조 노트</h4>
  <div class="note-item"><span class="c-plus">●</span><span><strong>Topic:</strong> detail</span></div>
</div>

<!-- Diff from benchmark -->
<div class="diff-box">
  <h4>Key differences</h4>
  <div class="diff-item"><span class="c-plus">＋</span><span><strong>Added:</strong> ...</span></div>
  <div class="diff-item"><span class="c-replace">⇄</span><span><strong>Replaced:</strong> ...</span></div>
  <div class="diff-item"><span class="c-minus">－</span><span><strong>Removed:</strong> ...</span></div>
</div>
```

Color classes: `.c-plus` `#0F6E56` · `.c-minus` `#A32D2D` · `.c-replace` `#185FA5`

---

## Language Convention

Mix English / Chinese / Korean in role labels — intentional, not an error:
骨架 (backbone), 拉丝 (stretch), 화수감 (water-feel), 탄력 (bounce)

---

## Document Structure

3 sections separated by `<hr class="divider">`:
1. **Benchmark vs Proposed** — two-column `.cols` grid (optional)
2. **Functional system detail** — `gel-grid` cards (optional)
3. **Prototype vN formula** — exact table (required)

---

## Full CSS (copy exactly into every new formula document)

```css
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#F8FBF9;color:#1C1C1C;padding:2rem;max-width:1200px;margin:0 auto}
h1{font-size:22px;font-weight:500;color:#1B4332;margin-bottom:4px}
.subtitle{font-size:13px;color:#6B7280;margin-bottom:2rem}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1rem}
.panel{background:#fff;border:0.5px solid #E5E7EB;border-radius:12px;overflow:hidden;margin-bottom:1rem}
.panel-head{padding:12px 16px;border-bottom:0.5px solid #E5E7EB}
.badge{display:inline-block;font-size:11px;font-weight:500;padding:2px 8px;border-radius:6px;margin-bottom:6px}
.badge-ref{background:#E1F5EE;color:#0F6E56}
.badge-new{background:#EEEDFE;color:#3C3489}
.badge-gel{background:#E6F1FB;color:#185FA5}
.badge-v1{background:#E6F1FB;color:#185FA5}
.badge-removed{background:#FCEBEB;color:#A32D2D}
.panel-head h3{font-size:15px;font-weight:500;color:#1C1C1C}
.panel-head p{font-size:12px;color:#6B7280;margin-top:2px}
.section-label{font-size:11px;font-weight:500;letter-spacing:0.04em;color:#6B7280;padding:10px 16px 4px;text-transform:uppercase;background:#F8FBF9}
.ing-row{display:grid;grid-template-columns:1fr auto;align-items:center;padding:7px 16px;border-bottom:0.5px solid #E5E7EB}
.ing-row:last-child{border-bottom:none}
.ing-name{font-size:13px;color:#1C1C1C;font-weight:500}
.ing-sub{font-size:11px;color:#6B7280;margin-top:1px}
.ing-pct{font-size:12px;font-weight:500;color:#6B7280;white-space:nowrap;margin-left:8px}
.hero-row .ing-name,.hero-row .ing-pct{color:#0F6E56}
.new-row .ing-name,.new-row .ing-pct{color:#3C3489}
.gel-row .ing-name,.gel-row .ing-pct{color:#185FA5}
.gel-section{margin-top:1.5rem}
.gel-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:0.75rem;margin-bottom:1rem}
.gel-card{background:#fff;border:0.5px solid #E5E7EB;border-radius:12px;overflow:hidden}
.gel-card-head{padding:10px 12px 8px;border-bottom:0.5px solid #E5E7EB;background:#E6F1FB}
.gel-card-head .fn{font-size:10px;font-weight:500;color:#185FA5;letter-spacing:0.04em;text-transform:uppercase}
.gel-card-head .nm{font-size:12px;font-weight:500;color:#0C447C;margin-top:2px;line-height:1.4}
.gel-card-body{padding:10px 12px}
.gel-card-body .pct{font-size:16px;font-weight:500;color:#1C1C1C;margin-bottom:4px}
.gel-card-body .desc{font-size:11px;color:#6B7280;line-height:1.5}
.gel-note-card{background:#fff;border:0.5px solid #E5E7EB;border-radius:12px;padding:1rem 1.25rem;margin-bottom:0.75rem}
.gel-note-card h5{font-size:13px;font-weight:500;color:#1C1C1C;margin-bottom:6px}
.gel-note-card p{font-size:12px;color:#6B7280;line-height:1.6}
.step{display:flex;gap:10px;font-size:12px;color:#6B7280;margin-bottom:6px;align-items:flex-start}
.step-num{background:#E6F1FB;color:#185FA5;font-weight:500;font-size:11px;border-radius:50%;width:20px;height:20px;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px}
table{width:100%;border-collapse:collapse}
th{font-size:11px;font-weight:500;color:#6B7280;text-align:left;padding:8px 16px;border-bottom:0.5px solid #E5E7EB;background:#F8FBF9}
th:last-child,th:nth-last-child(2){text-align:right}
td{font-size:13px;padding:8px 16px;border-bottom:0.5px solid #E5E7EB;vertical-align:top}
tr:last-child td{border-bottom:none}
.td-name{font-weight:500;color:#1C1C1C}
.td-sub{font-size:11px;color:#6B7280;margin-top:2px}
.td-pct{text-align:right;font-weight:500;white-space:nowrap;color:#6B7280}
.td-role{font-size:12px;color:#6B7280}
.row-hero td .td-name,.row-hero .td-pct{color:#0F6E56}
.row-gel td .td-name,.row-gel .td-pct{color:#185FA5}
.row-active td .td-name,.row-active .td-pct{color:#3C3489}
.section-row td{background:#F8FBF9;font-size:11px;font-weight:500;color:#6B7280;letter-spacing:0.04em;text-transform:uppercase;padding:6px 16px}
.total-row td{font-weight:500;font-size:13px;border-top:1px solid #D1D5DB}
.tag{display:inline-block;font-size:10px;padding:1px 6px;border-radius:6px;margin-left:6px;vertical-align:middle}
.tag-del{background:#FCEBEB;color:#A32D2D}
.tag-sub{background:#FAEEDA;color:#633806}
.tag-optional{background:#E5E7EB;color:#4B5563}
.warn-cell{font-size:11px;color:#92400E;background:#FFFBEB;padding:6px 16px 8px;border-bottom:0.5px solid #E5E7EB;line-height:1.6}
.note-box{background:#F8FBF9;border:0.5px solid #E5E7EB;border-radius:12px;padding:1rem 1.25rem;margin-top:1rem}
.note-box h4{font-size:13px;font-weight:500;color:#1C1C1C;margin-bottom:8px}
.note-item{display:flex;gap:8px;font-size:12px;color:#6B7280;margin-bottom:5px;align-items:flex-start;line-height:1.5}
.diff-box{background:#F8FBF9;border:0.5px solid #E5E7EB;border-radius:12px;padding:1rem 1.25rem;margin-bottom:1rem}
.diff-box h4{font-size:13px;font-weight:500;color:#1C1C1C;margin-bottom:8px}
.diff-item{display:flex;gap:8px;font-size:12px;color:#6B7280;margin-bottom:5px;align-items:flex-start;line-height:1.5}
.c-plus{color:#0F6E56}.c-minus{color:#A32D2D}.c-replace{color:#185FA5}
.divider{border:none;border-top:2px solid #E5E7EB;margin:2.5rem 0}
.section-title{font-size:16px;font-weight:500;color:#1B4332;margin-bottom:4px}
.section-desc{font-size:13px;color:#6B7280;margin-bottom:1rem}
@media print{
  @page{size:A4;margin:15mm 12mm}
  body{background:#fff;padding:0;max-width:100%;font-size:11px}
  h1{font-size:16px}
  .subtitle{font-size:10px;margin-bottom:1rem}
  .cols{grid-template-columns:1fr 1fr;gap:0.5rem}
  .panel{border:1px solid #ccc;border-radius:0;break-inside:avoid;margin-bottom:0.5rem}
  .panel-head{padding:8px 12px}
  .badge{-webkit-print-color-adjust:exact;print-color-adjust:exact}
  .section-label{background:#f0f0f0 !important;-webkit-print-color-adjust:exact;print-color-adjust:exact;padding:6px 12px 3px}
  .ing-row{padding:5px 12px}
  .ing-name{font-size:11px}
  .ing-sub{font-size:10px}
  .ing-pct{font-size:10px}
  .section-row td{background:#f0f0f0 !important;-webkit-print-color-adjust:exact;print-color-adjust:exact;padding:4px 12px}
  .warn-cell{background:#fffbeb !important;-webkit-print-color-adjust:exact;print-color-adjust:exact;border-left:3px solid #d97706;padding:5px 12px}
  th{background:#f0f0f0 !important;-webkit-print-color-adjust:exact;print-color-adjust:exact;padding:5px 12px;font-size:10px}
  td{padding:5px 12px;font-size:11px}
  .td-sub{font-size:9px}
  .gel-grid{grid-template-columns:repeat(4,1fr);gap:0.4rem;break-inside:avoid}
  .gel-card{border:1px solid #ccc;border-radius:0;break-inside:avoid}
  .gel-card-head{background:#e6f1fb !important;-webkit-print-color-adjust:exact;print-color-adjust:exact;padding:6px 8px}
  .gel-card-body{padding:6px 8px}
  .gel-card-body .pct{font-size:13px}
  .gel-card-body .desc{font-size:9px}
  .gel-note-card{border:1px solid #ccc;border-radius:0;break-inside:avoid;padding:0.6rem 0.8rem;margin-bottom:0.4rem}
  .step{font-size:10px;margin-bottom:4px}
  .step-num{background:#e6f1fb !important;-webkit-print-color-adjust:exact;print-color-adjust:exact;width:16px;height:16px;font-size:9px}
  .note-box,.diff-box{border:1px solid #ccc;border-radius:0;padding:0.6rem 0.8rem;break-inside:avoid}
  .note-item,.diff-item{font-size:10px;margin-bottom:3px}
  .divider{margin:1rem 0;border-top:1px solid #ccc}
  .section-title{font-size:13px}
  .section-desc{font-size:10px}
  .total-row td{font-size:11px}
  .tag{font-size:9px;padding:1px 4px}
  tr{break-inside:avoid}
  table{break-inside:auto}
  thead{display:table-header-group}
}
```
