# Design System

Stronzi uses a carefully curated design system inspired by natural earth tones, providing a warm and sophisticated aesthetic with full dark mode support.

## 🎨 Color Palette

The color system is defined using CSS custom properties in `app/app.css` and extended through Tailwind CSS.

### Light Mode Colors

**Primary Colors**

| Color  | Hex       | Usage                  | Tailwind Class |
| ------ | --------- | ---------------------- | -------------- |
| Sand   | `#F5E6D3` | Light backgrounds      | `bg-sand`      |
| Desert | `#D4A574` | Warm accents           | `bg-desert`    |
| Sea    | `#5B7C8D` | Primary actions, links | `bg-sea`       |
| Dusk   | `#4A4A4A` | Primary text           | `text-dusk`    |

**Secondary Colors**

| Color      | Hex       | Usage              | Tailwind Class  |
| ---------- | --------- | ------------------ | --------------- |
| Light Sand | `#FAF6F1` | Subtle backgrounds | `bg-light-sand` |
| Dark Sand  | `#E8D4B8` | Borders, dividers  | `bg-dark-sand`  |
| Terracotta | `#C67D5B` | Secondary accents  | `bg-terracotta` |

**Accent Colors**

| Color   | Hex       | Usage              | Tailwind Class      |
| ------- | --------- | ------------------ | ------------------- |
| Gold    | `#D4AF37` | Premium highlights | `bg-accent-gold`    |
| Oxblood | `#800020` | Important accents  | `bg-accent-oxblood` |
| Bronze  | `#CD7F32` | Metallic accents   | `bg-accent-bronze`  |

### Dark Mode Colors

**Primary Colors**

| Color      | Hex       | Usage                  | Tailwind Class    |
| ---------- | --------- | ---------------------- | ----------------- |
| Deep Sea   | `#1A2930` | Dark backgrounds       | `bg-deep-sea`     |
| Sea        | `#5B7C8D` | Primary actions, links | `bg-sea`          |
| Sunset     | `#F7941D` | Warm highlights        | `bg-sunset`       |
| Light Sand | `#FAF6F1` | Primary text           | `text-light-sand` |

### Text Colors

| Usage          | Light Mode     | Dark Mode            | Tailwind Class        |
| -------------- | -------------- | -------------------- | --------------------- |
| Primary text   | Dusk `#4A4A4A` | Light Sand `#FAF6F1` | `text-text-primary`   |
| Secondary text | Sea `#5B7C8D`  | Desert `#D4A574`     | `text-text-secondary` |

## 📝 Typography

Stronzi uses two premium font families for a sophisticated look.

### Font Families

**Display Font: Cabinet Grotesk**

- **Usage:** Headings, titles, hero text
- **Characteristics:** Modern, geometric, bold
- **Tailwind class:** `font-display`

```tsx
<h1 className='font-display text-6xl'>Heading</h1>
```

**Body Font: Plus Jakarta Sans**

- **Usage:** Body text, UI elements, paragraphs
- **Characteristics:** Clean, readable, friendly
- **Tailwind class:** `font-sans`

```tsx
<p className='font-sans text-base'>Body text</p>
```

### Font Sizes (Tailwind Scale)

For **1080×1920 templates**, use larger sizes:

| Class      | Size  | Recommended Use        |
| ---------- | ----- | ---------------------- |
| `text-9xl` | 128px | Main headlines         |
| `text-8xl` | 96px  | Subheadlines           |
| `text-7xl` | 72px  | Section titles         |
| `text-6xl` | 60px  | Large text             |
| `text-5xl` | 48px  | Prominent text         |
| `text-4xl` | 36px  | Body text in templates |
| `text-3xl` | 30px  | Secondary text         |
| `text-2xl` | 24px  | Small text             |

For **UI elements** (generator, gallery):

| Class       | Size | Recommended Use   |
| ----------- | ---- | ----------------- |
| `text-3xl`  | 30px | Page headings     |
| `text-2xl`  | 24px | Section headings  |
| `text-xl`   | 20px | Large UI text     |
| `text-lg`   | 18px | Prominent UI text |
| `text-base` | 16px | Body text         |
| `text-sm`   | 14px | Small text        |
| `text-xs`   | 12px | Captions          |

### Font Weights

| Class           | Weight | Usage           |
| --------------- | ------ | --------------- |
| `font-light`    | 300    | Subtle text     |
| `font-normal`   | 400    | Body text       |
| `font-medium`   | 500    | Emphasis        |
| `font-semibold` | 600    | Headings        |
| `font-bold`     | 700    | Strong emphasis |

### Letter Spacing

| Class              | Value   | Usage                       |
| ------------------ | ------- | --------------------------- |
| `tracking-refined` | -0.02em | Tight, elegant spacing      |
| `tracking-elegant` | 0.05em  | Wide, sophisticated spacing |

## 🎭 Using the Design System

### In Templates

```tsx
const MyTemplate: React.FC<Props> = ({ title, subtitle, content }) => (
  <div className='w-[1080px] h-[1920px] bg-sand dark:bg-deep-sea'>
    <h1 className='font-display text-9xl text-dusk dark:text-light-sand tracking-refined'>{title}</h1>
    <h2 className='font-display text-6xl text-sea dark:text-sunset'>{subtitle}</h2>
    <p className='font-sans text-4xl text-text-secondary'>{content}</p>
  </div>
);
```

### In UI Components

```tsx
const Button: React.FC = ({ children }) => (
  <button
    className='
    px-8 py-3.5 
    bg-sea hover:bg-desert 
    text-white 
    font-sans font-medium
    tracking-elegant
    transition-all duration-400
    border border-transparent
  '
  >
    {children}
  </button>
);
```

## 🌓 Dark Mode

Stronzi automatically detects system preference for dark mode.

### How It Works

Configured in `tailwind.config.js`:

```js
darkMode: 'media'; // Uses system preference
```

### Using Dark Mode Classes

```tsx
{
  /* Background adapts to theme */
}
<div className='bg-light-sand dark:bg-deep-sea'>
  {/* Text adapts */}
  <p className='text-dusk dark:text-light-sand'>Text content</p>

  {/* Borders adapt */}
  <div className='border-dusk dark:border-white'>Content</div>
</div>;
```

### Best Practices

- **Always provide dark variants** for colored elements
- **Test both modes** during development
- **Ensure sufficient contrast** in both themes
- **Use semantic color variables** (`text-primary`, not hardcoded colors)

## 📐 Spacing

Stronzi extends Tailwind's spacing scale:

### Custom Spacing Values

| Class             | Value         | Usage                |
| ----------------- | ------------- | -------------------- |
| `w-128` / `h-128` | 32rem (512px) | Large elements       |
| `w-144` / `h-144` | 36rem (576px) | Extra large elements |

### Standard Spacing Scale

Use Tailwind's default scale for margins, padding:

```tsx
{/* Padding */}
<div className="p-4">1rem (16px)</div>
<div className="p-8">2rem (32px)</div>
<div className="p-16">4rem (64px)</div>

{/* Margin */}
<div className="mt-6">1.5rem (24px) top margin</div>
<div className="mb-12">3rem (48px) bottom margin</div>

{/* Gap (for flex/grid) */}
<div className="flex gap-4">1rem gap</div>
<div className="grid gap-8">2rem gap</div>
```

## 🎨 Gradients

### Background Gradients

```tsx
{/* Linear gradients */}
<div className="bg-gradient-to-b from-sea to-deep-sea" />
<div className="bg-gradient-to-r from-sand via-desert to-terracotta" />
<div className="bg-gradient-to-br from-sunset to-accent-gold" />

{/* With opacity */}
<div className="bg-gradient-to-t from-black/50 to-transparent" />
```

### Text Gradients

```tsx
<h1
  className='
  bg-gradient-to-r from-sea to-sunset
  bg-clip-text text-transparent
  font-display text-9xl
'
>
  Gradient Text
</h1>
```

## 🌈 Opacity & Transparency

### Background Opacity

```tsx
<div className="bg-sea/30">30% opacity</div>
<div className="bg-black/50">50% opacity</div>
<div className="bg-white/10">10% opacity</div>
```

### Text Opacity

```tsx
<p className="text-dusk/70">70% opacity text</p>
<span className="text-white/90">90% opacity text</span>
```

## 🎭 Effects

### Shadows

```tsx
{/* Box shadows */}
<div className="shadow-sm">Small shadow</div>
<div className="shadow-md">Medium shadow</div>
<div className="shadow-lg">Large shadow</div>
<div className="shadow-2xl">Extra large shadow</div>
```

### Backdrop Effects

```tsx
{/* Blur */}
<div className="backdrop-blur-sm">Small blur</div>
<div className="backdrop-blur-md">Medium blur</div>

{/* Custom blur */}
<div className="backdrop-blur-luxury">Luxury blur (10px)</div>
```

### Transitions

```tsx
{/* Duration */}
<div className="transition-all duration-400">400ms transition</div>
<div className="transition-colors duration-600">600ms transition</div>

{/* Easing */}
<div className="transition ease-in-out">Smooth easing</div>
```

## 📏 Container

The container is centered with responsive padding:

```tsx
<div className='container'>{/* Content */}</div>
```

**Padding by breakpoint:**

- Default: 1rem (16px)
- sm: 2rem (32px)
- lg: 4rem (64px)
- xl: 5rem (80px)
- 2xl: 6rem (96px)

## 🎯 Example Compositions

### Card Component

```tsx
<div
  className='
  bg-light-sand dark:bg-deep-sea
  border border-dark-sand dark:border-sea
  p-8
  shadow-lg
  transition-all duration-400
  hover:shadow-2xl
'
>
  <h3 className='font-display text-2xl text-dusk dark:text-light-sand mb-4'>Card Title</h3>
  <p className='font-sans text-base text-text-secondary'>Card content</p>
</div>
```

### Hero Section

```tsx
<section
  className='
  min-h-screen
  bg-gradient-to-b from-light-sand to-sand
  dark:from-deep-sea dark:to-sea/50
  flex items-center justify-center
'
>
  <div className='container'>
    <h1
      className='
      font-display text-7xl md:text-9xl
      text-dusk dark:text-light-sand
      tracking-refined
      mb-8
    '
    >
      Hero Heading
    </h1>
    <p
      className='
      font-sans text-xl md:text-2xl
      text-text-secondary
      max-w-2xl
    '
    >
      Subtitle text
    </p>
  </div>
</section>
```

## 🔗 CSS Variables

All colors are defined as CSS variables in `app/app.css`:

```css
:root {
  --color-accent-gold: #d4af37;
  --color-accent-oxblood: #800020;
  --color-accent-bronze: #cd7f32;
  --color-sand: #f5e6d3;
  --color-desert: #d4a574;
  /* ... more variables */
}
```

You can use them directly:

```tsx
<div style={{ backgroundColor: 'var(--color-sea)' }}>Custom styling</div>
```

## 📚 Related Documentation

- **[Creating Templates](Creating-Templates.md)** - Apply the design system
- **[Configuration](Configuration.md)** - Customize the design system

---

[← Back to Creating Templates](Creating-Templates.md) | [Next: API Reference →](API-Reference.md)
