# Creating Templates

Learn how to build custom story templates for Stronzi.

## 📋 Template Anatomy

Every Stronzi template consists of three parts:

1. **Props Interface** - Defines the template's data structure
2. **Field Definitions** - Describes form inputs
3. **Component** - Renders the visual template

## 🎯 Basic Template Structure

```tsx
import React from 'react';
import type { FieldDef } from './types';

// 1. Props Interface
export interface MyTemplateProps {
  title: string;
  imageUrl: string;
}

// 2. Default Values
export const defaultProps: MyTemplateProps = {
  title: 'Default Title',
  imageUrl: 'https://example.com/default.jpg'
};

// 3. Field Definitions
export const fields: Array<FieldDef<MyTemplateProps>> = [
  {
    key: 'title',
    label: 'Title',
    type: 'text',
    placeholder: 'Enter title...'
  },
  {
    key: 'imageUrl',
    label: 'Image URL',
    type: 'text',
    placeholder: 'https://...'
  }
];

// 4. Template Component (1080×1920)
const MyTemplate: React.FC<MyTemplateProps> = ({ title, imageUrl }) => {
  return (
    <div className='w-[1080px] h-[1920px] bg-sea relative overflow-hidden'>
      <img src={imageUrl} alt='Background' className='absolute inset-0 w-full h-full object-cover' />
      <div className='relative z-10 flex items-center justify-center h-full'>
        <h1 className='font-display text-9xl text-white'>{title}</h1>
      </div>
    </div>
  );
};

export default MyTemplate;
```

## 🔧 Field Types

Stronzi supports several field types for form generation:

### Text Field

```tsx
{
  key: 'title',
  label: 'Title',
  type: 'text',
  placeholder: 'Enter title...'
}
```

**Use for:** Short text like titles, names, URLs

### Date Field

Use `type: 'date'` for a calendar picker. The editor stores a `YYYY-MM-DD` string
(or an empty string when cleared); the template owns how that date is displayed.
Newspaper Front Page formats it as `October 3, 2026`.

### Textarea Field

```tsx
{
  key: 'description',
  label: 'Description',
  type: 'textarea',
  placeholder: 'Enter description...'
}
```

**Use for:** Longer text, paragraphs, multi-line content

### Number Field

```tsx
{
  key: 'fontSize',
  label: 'Font Size',
  type: 'number',
  placeholder: '24'
}
```

**Use for:** Numeric values, sizes, quantities

### Image URL Field

```tsx
{
  key: 'backgroundImage',
  label: 'Background Image',
  type: 'text',  // Use 'text' type for URLs
  placeholder: 'https://example.com/image.jpg'
}
```

**Use for:** Image URLs (future: file upload support)

## 📏 Template Dimensions

Templates should declare and use explicit dimensions that match their intended output format:

```tsx
<div className='w-[1080px] h-[1920px]'>{/* Template content */}</div>
```

### Common Dimensions

- Story format: 1080×1920 (9:16)
- Square post: 1080×1080 (1:1)
- Portrait post: 1080×1350 (4:5)
- YouTube thumbnail: 1280×720 (16:9)
- Letter document: 816×1056 (8.5×11 at 96 DPI preview)
- CD front cover: 1500×1500 (square PNG)

### CD cover template

Choose **CD Cover** in `/generate` to edit the cover image, top line, main title,
and optional subtitle. It works for any kind of CD. The default artwork is packaged locally, and the image
field also accepts a local upload or a CORS-enabled URL. The preview and PNG
export use a 1500×1500 square canvas. Use **Print PDF (120 × 120 mm)** to get a
front insert at physical jewel-case size; print it at 100% or actual size. The
PDF keeps the type and gaulatti mark as vectors. The mark sits above the red
accent line, with balanced spacing around the line. This template produces front artwork only; it
does not include a jewel-case spine, back panel, bleed, or print marks. Check
your printer's dieline before sending it to a commercial printer.

### Newspaper front page

**Newspaper Front Page** (`newspaper_front_page`) is available in the gallery at
`/preview/newspaper_front_page` and in the template selector at `/generate`.
Its 1080×1350 (4:5) portrait canvas matches Brokaw's Instagram post format. PNG
exports use those exact dimensions. The gallery defaults are the visual fixture;
all headlines and edition details are fictional. The default publication name is `banger`.

A full-page color photograph fills the canvas. The composition adapts Brokaw's
Instagram and Broadway's CD-cover visual language: Encode Sans headlines,
the gaulatti mark, and the `#b21100` accent. A white newspaper masthead, large date
and volume line above it, and rules distinguish it from a magazine cover.
One large headline, an optional one-line deck, and two short optional teasers
keep the copy sparse. The photograph remains visible between the masthead and
lead headline; top and bottom gradients provide contrast behind the text.

The 13 editable fields cover publication details, photograph/accessible description, lead copy
and the two teasers. Select the issue date with the editor's calendar control;
its `YYYY-MM-DD` value is automatically formatted as month, day and year
on the cover, without a browser time-zone shift. Clear the date to leave it blank;
invalid date values display `Invalid issue date`. Clear the deck or either teaser headline to omit that
content; either teaser works independently. Headline line breaks are preserved,
and supplied text is HTML-escaped. Upload a local image or use a CORS-enabled
image URL. Photographs are center-cropped to fill the portrait canvas.
Aboro Regular is used only for the publication name. Its user-supplied WOFF2 is
packaged at `public/fonts/aboro-regular.woff2`; the source is the downloaded
`strong-bold-font-aboro-2026-04-07-05-46-51-utc/Aboro-Regular.woff2` font package.
Aboro, Encode Sans and Libre Franklin faces are declared in `FONT_SETS.newspaper`
and embedded in PNG export from the same font contract as the preview.
The gaulatti logo and Aboro masthead share the same 96px line-height token;
the logo keeps its original proportions. The masthead has 36px of padding above
and 32px below for separation from the date line and horizontal rule. The photograph's accessible description
is used only as image alt text; no photo-credit line appears on the cover.
The artwork does not change with the editor's light/dark theme.
There is no slogan, cover price, publication website footer, story page reference
or page number. The date and volume use 30px Encode Sans Semibold (600), with larger section labels and teaser headlines
for phone viewing.

Keep headlines short and inspect the live preview before export: this is a
fixed composition, without article pagination or PDF/physical print output.
The default photograph uses the user-supplied FifthBell CDN AVIF directly:
`https://cdn.fifthbell.com/media/gotham-chicago-nwsl-sep-25-2026-gotham.chicago.20260926-20260925-212357-001638-DSC03848.avif`.
The CDN supplies `Access-Control-Allow-Origin: *` for browser preview and PNG embedding.

Implementation: `TemplateNewspaperFrontPage.tsx`, `newspaperFrontPageData.ts`, and
`newspaper-front-page.hbs`. `newspaper-front-page.test.ts` checks the real fixture,
all editable-field bindings, full-page image contract, dimensions, escaping,
line breaks, and independent optional content.

### Newspaper front page (landscape)

**Newspaper Front Page (Landscape)** (`newspaper_front_page_landscape`) is the same
cover on a 7008×4672 (3:2) canvas, matching a 7008×4672 photograph. It is available at
`/preview/newspaper_front_page_landscape` and in the `/generate` selector, and PNG
export is exactly 7008×4672. It shares the portrait template's props, fields, fixture,
date formatting and fonts (`FONT_SETS.newspaper`); only the layout differs. The
masthead, lead headline (left-aligned, at most 5200px wide) and two teasers are laid out
for the wide frame at 4× a 1752×1168 design grid. The preview and gallery scales are small
(0.1 and 0.05) because of the canvas size, and a 7008×4672 export is memory heavy.

Implementation: `TemplateNewspaperFrontPageLandscape.tsx`,
`newspaper-front-page-landscape.hbs` and the landscape constants in
`newspaperFrontPageData.ts`; `newspaper-front-page-landscape.test.ts` covers the
dimensions, field bindings and optional content.

## 🎨 Styling Templates

### Using Tailwind CSS

Stronzi uses Tailwind CSS with custom design tokens:

```tsx
<div className='w-[1080px] h-[1920px] bg-sand'>
  <h1 className='font-display text-9xl text-sea'>Title</h1>
  <p className='font-sans text-4xl text-dusk'>Subtitle</p>
</div>
```

### Custom Colors

Use the design system colors:

```tsx
{/* Backgrounds */}
<div className="bg-sand">Light</div>
<div className="bg-sea">Primary</div>
<div className="bg-deep-sea">Dark</div>

{/* Text */}
<p className="text-dusk">Primary text</p>
<p className="text-desert">Accent</p>
<p className="text-sunset">Highlight</p>
```

See [Design System](Design-System) for the complete palette.

### Typography

```tsx
{/* Display font (Cabinet Grotesk) */}
<h1 className="font-display text-9xl font-bold">Heading</h1>

{/* Body font (Plus Jakarta Sans) */}
<p className="font-sans text-3xl">Body text</p>

{/* Letter spacing */}
<span className="tracking-refined">Tight spacing</span>
<span className="tracking-elegant">Wide spacing</span>
```

### Responsive Text Sizing

For 1080×1920 templates, use larger text sizes:

```tsx
{/* Recommended sizes */}
<h1 className="text-9xl">Main heading (128px)</h1>
<h2 className="text-8xl">Subheading (96px)</h2>
<h3 className="text-7xl">Section title (72px)</h3>
<p className="text-4xl">Body text (36px)</p>
<small className="text-2xl">Small text (24px)</small>
```

## 🖼️ Working with Images

### Background Images

```tsx
<div className='relative w-[1080px] h-[1920px]'>
  <img src={imageUrl} alt='Background' className='absolute inset-0 w-full h-full object-cover' />
  <div className='relative z-10'>{/* Content overlays background */}</div>
</div>
```

### Image Overlays

```tsx
{
  /* Gradient overlay */
}
<div className='absolute inset-0 bg-gradient-to-b from-black/50 to-transparent' />;

{
  /* Color overlay */
}
<div className='absolute inset-0 bg-sea/30' />;

{
  /* Blur overlay */
}
<div className='absolute inset-0 backdrop-blur-sm' />;
```

### Multiple Images

```tsx
export interface GalleryProps {
  image1: string;
  image2: string;
  image3: string;
}

const Gallery: React.FC<GalleryProps> = ({ image1, image2, image3 }) => (
  <div className='w-[1080px] h-[1920px] grid grid-rows-3'>
    <img src={image1} className='w-full h-full object-cover' />
    <img src={image2} className='w-full h-full object-cover' />
    <img src={image3} className='w-full h-full object-cover' />
  </div>
);
```

## 🎭 Advanced Patterns

### Conditional Rendering

```tsx
interface ConditionalProps {
  showImage: boolean;
  imageUrl: string;
  title: string;
}

const Conditional: React.FC<ConditionalProps> = ({ showImage, imageUrl, title }) => (
  <div className='w-[1080px] h-[1920px] bg-sand'>
    {showImage && <img src={imageUrl} className='w-full h-1/2 object-cover' />}
    <h1 className='text-9xl'>{title}</h1>
  </div>
);
```

### Dynamic Styling

```tsx
interface DynamicProps {
  backgroundColor: string;
  textColor: string;
  title: string;
}

const Dynamic: React.FC<DynamicProps> = ({ backgroundColor, textColor, title }) => (
  <div className='w-[1080px] h-[1920px]' style={{ backgroundColor }}>
    <h1 style={{ color: textColor }}>{title}</h1>
  </div>
);

// Field definition for color picker (as text input)
export const fields: Array<FieldDef<DynamicProps>> = [
  { key: 'backgroundColor', label: 'Background Color', type: 'text', placeholder: '#F5E6D3' },
  { key: 'textColor', label: 'Text Color', type: 'text', placeholder: '#4A4A4A' },
  { key: 'title', label: 'Title', type: 'text' }
];
```

### Computed Values

```tsx
interface ComputedProps {
  firstName: string;
  lastName: string;
}

const Computed: React.FC<ComputedProps> = ({ firstName, lastName }) => {
  const fullName = `${firstName} ${lastName}`;
  const initials = `${firstName[0]}${lastName[0]}`.toUpperCase();

  return (
    <div className='w-[1080px] h-[1920px] bg-sea flex flex-col items-center justify-center'>
      <div className='text-9xl font-bold text-white mb-8'>{initials}</div>
      <h1 className='text-6xl text-white'>{fullName}</h1>
    </div>
  );
};
```

## 📦 Registering Templates

After creating your template, register it in `app/templates/index.ts`:

```tsx
import MyTemplate, { defaultProps as myDefaults, fields as myFields, type MyTemplateProps } from './MyTemplate';

const templates: TemplateDefinition<any>[] = [
  {
    id: 'my-template', // Unique ID (URL-safe)
    name: 'My Template', // Display name
    component: MyTemplate, // React component
    defaultProps: myDefaults, // Default values
    fields: myFields // Field definitions
  }
  // ... other templates
];

export { templates };
```

### Template ID Guidelines

- Use lowercase kebab-case: `my-template`
- Make it descriptive: `photo-collage`
- Keep it short: `quote-card`
- Avoid special characters

## ✅ Testing Your Template

### Development Testing

1. **Create the template file** in `app/templates/`
2. **Register it** in `app/templates/index.ts`
3. **Save files** - Dev server hot reloads
4. **Navigate to** `/generate`
5. **Select your template** from dropdown
6. **Test all fields** - Ensure they work
7. **Preview changes** - Check real-time updates
8. **Export PNG** - Verify output

### Checklist

- [ ] Template is exactly 1080×1920px
- [ ] All fields are editable
- [ ] Preview updates in real-time
- [ ] Text is readable
- [ ] Images load correctly
- [ ] Export works properly
- [ ] Looks good in light and dark mode
- [ ] No console errors
- [ ] TypeScript types are correct

## 💡 Best Practices

### Design

- **Keep text readable** - Use sufficient contrast
- **Test with different content** - Long and short text
- **Consider mobile viewing** - Text shouldn't be too small
- **Use web-safe fonts** - Or ensure custom fonts load
- **Plan for images** - Handle different aspect ratios

### Code

- **Type everything** - Use TypeScript interfaces
- **Provide good defaults** - Template should look good initially
- **Add placeholders** - Help users understand expected input
- **Handle edge cases** - Empty strings, missing images
- **Comment complex logic** - Help future maintainers

### Performance

- **Optimize images** - Use appropriate sizes
- **Minimize re-renders** - Use React best practices
- **Keep component simple** - Complex logic in separate functions
- **Test export speed** - Large images may slow down

## 📚 Examples

See the included templates for inspiration:

- **TemplateSanremoStory** - Full-featured example with images and text overlays

## 🔗 Related Documentation

- **[Design System](Design-System)** - Colors and typography
- **[API Reference](API-Reference)** - Template system API
- **[Type System](Type-System)** - TypeScript patterns

---

[← Back to User Guide](User-Guide) | [Next: Design System →](Design-System)
