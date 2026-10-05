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

Resume cards are grouped by `buildResumePaginatedCards` for both preview and PDF.
After rendering, PDF export validates the actual text line bounds and page count.
Content outside the printable area rejects the export instead of downloading a
clipped document. Oversized profile/sidebar content must be shortened; the
sidebar is not continued onto another page.

For the fictional visual regression fixture, select **Resume Letter** at
`/generate`, choose **Load JSON**, and open
`public/resume-pagination-example.json`. The result must have three experience
cards on page one, the fourth card and eleven earlier-experience items on page
two, and consecutive visible page numbers. Verify both preview pages and use
**Export PDF (Letter)** to inspect the downloaded PDF.

`app/pdf/resume-pagination.test.ts` exercises JSON parsing, the real PDF document,
packaged fonts, complete content, page dimensions/count, longer timelines, and
oversized-sidebar rejection. Run `npm test`, `npm run typecheck`, and
`npm run build` after resume changes. The browser and PDF use different layout
engines, so visual review is still required for changes to wrapping or decoration.
