# Resume preview and PDF export

The Resume Letter template uses a 612 × 792 canvas in the browser and US Letter
pages in its vector PDF. Each preview pixel maps to one PDF point. Both renderers
share page geometry and core typography through `app/templates/resumeGeometry.ts`
and use the same packaged Encode Sans and Libre Franklin static font faces.
The PDF loads WOFF versions of those faces because its renderer does not support
WOFF2. It preserves selectable text and embedded fonts.

The PDF's sidebar and main columns have explicit 792-point heights. Their flex
content must not enlarge a column and cause an empty overflow sheet. Page one
uses the preview's 38-point main bottom inset; subsequent pages use 40 points.
The sidebar footer stays within its page's bottom inset.

Both renderers follow one plan from `buildResumePaginatedCards`
(`app/templates/resumeSecondaryLayout.ts`). It runs before rendering, so it
estimates heights instead of measuring the DOM:

- Text is word-wrapped against the real advance widths of the packaged fonts
  (`app/templates/resumeTextMetrics.ts`, measured with canvas `measureText`).
  Kerning is ignored, so estimates run slightly wide and never under-count lines.
- Card, heading and sidebar heights mirror the paddings, margins, gaps and line
  heights of the preview components. Page one's main-column budget subtracts the
  name/contact header. If you change spacing or typography in
  `resume-letter-shared.tsx` or either page template, update the matching
  constants in the plan.
- Cards are never split. A card that does not fit moves to the next page.
- Earlier Experience is grouped by role so a long early career stays short.
  Each role prints as one line ("Lead Web Developer · 2013 – 2016"). Its
  positions run in below it as "Company (Location · dates)", separated by `•`.
  Consecutive positions that share a location and have no dates of their own
  print as one entry with the location written once, e.g. "CyberCenter,
  Cumplo and LINETS (Santiago, Chile)". Only adjacent positions merge, so the
  authored order is kept; reorder positions to bring same-city jobs together.
- The page-one sidebar keeps Education, Languages and the intro. It fills the
  remaining space with Expertise groups in order. Groups that do not fit continue
  under **Continued** in the sidebar of page two and later pages. If only the
  sidebar overflows, a continuation page is added with an empty main column.

The preview is the larger renderer, so a plan that fits the preview also fits
the PDF. After rendering, PDF export still checks the actual text line bounds
and page count. If content falls outside the printable area, export fails
instead of downloading a clipped document. Education, Languages and the intro
are not paginated: if they overflow page one's sidebar on their own, the export
fails and that content must be shortened.

For the fictional visual regression fixture, select **Resume Letter** at
`/generate`, choose **Load JSON**, and open
`public/resume-pagination-example.json`. The result must have two experience
cards on page one. Page two holds the other two, followed by Earlier Experience
as two role groups (Web Developer with ten positions, IT Manager with one), so
the resume stays at two pages. Six Expertise groups go in page one's sidebar, with
**Tools & Practices** continued on page two. Page numbers must be consecutive. Verify both preview pages and use
**Export PDF (Letter)** to inspect the downloaded PDF.

`app/templates/resume-pagination-layout.test.ts` pins the wrap estimator to line
counts measured in the browser and checks the plan's budgets and Expertise
continuation. `app/pdf/resume-pagination.test.ts` covers JSON parsing, the real
PDF document, packaged fonts, complete content, page dimensions and count,
longer timelines, Expertise continued in the sidebar, and rejection of an
oversized sidebar. Run `npm test`, `npm run typecheck`, and
`npm run build` after resume changes. The browser and PDF use different layout
engines, so visual review is still required for changes to wrapping or decoration.

## Earlier Experience in the resume JSON

Schema `2.1.0` stores earlier roles as groups. The author decides what goes in
each group, how it is labelled, and in what order. The editor's Up/Down buttons
reorder roles, and positions within a role.

```json
"earlierExperiences": [
  {
    "role": "Lead Web Developer",
    "date": "2013 – 2016",
    "positions": [
      { "company": "Example Labs", "location": "Example City" },
      { "company": "Example Co", "location": "Example City", "date": "Jan 2015 – Mar 2015" }
    ]
  }
]
```

`role` and each position's `company` are required. `date` and `location` are
optional. Files with schema `2.0.0` still load: each free-text Earlier
Experience entry becomes a role with that text and no positions. **Download
Template** always writes `2.1.0`.

## Staff archetype chart

An optional `staffArchetype` section adds a chart to the page-one sidebar,
between Education and Expertise. It plots exactly four archetypes on the
corners of a square, clockwise from the top-left in the order the JSON lists
them. Each score runs 0–5 from the centre (0) to the corner (5). The filled
shape is **Demonstrated** and the dashed outline is **Next-role affinity**.

```json
"staffArchetype": {
  "primary": "right_hand",
  "secondary": "tech_lead",
  "archetypes": [
    { "id": "tech_lead", "label": "Tech Lead", "demonstrated": 4.5, "affinity": 4.9 },
    { "id": "right_hand", "label": "Right Hand", "demonstrated": 4.5, "affinity": 4.9 },
    { "id": "solver", "label": "Solver", "demonstrated": 4.5, "affinity": 3.6 },
    { "id": "architect", "label": "Architect", "demonstrated": 4.1, "affinity": 3.5 }
  ]
}
```

- The ranking is shown on the corner labels, with no extra text: the primary
  is bold in the accent colour, the secondary is regular, the others are
  muted. `secondary` is optional.
- Validation fails with a reason when there aren't exactly four archetypes,
  ids repeat, a label is empty, a score is outside 0–5, or `primary` /
  `secondary` don't name a listed id (or name the same one).
- The block has a fixed height (`STAFF_ARCHETYPE_BLOCK_HEIGHT`, 144pt) that
  the sidebar plan reserves on page one, so fewer Expertise groups fit there
  and the rest continue on page two. The geometry lives in
  `app/templates/resumeArchetype.ts` and is shared by the preview and the PDF.
- The editor's Staff Archetype section adds or removes the chart, picks the
  primary and secondary, edits labels and scores, and reorders the corners.
- Without `staffArchetype` there is no chart, and the sidebar is unchanged.
