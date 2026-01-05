# Project Structure

Understanding the Stronzi codebase organization and architecture.

## 📂 Directory Overview

```
stronzi/
├── app/                      # Application source code
│   ├── templates/           # Template system
│   ├── routes/              # Page routes
│   ├── utils/               # Utility functions
│   ├── welcome/             # Welcome component
│   ├── app.css              # Global styles
│   ├── root.tsx             # Root layout
│   └── routes.ts            # Route configuration
├── public/                  # Static assets
├── build/                   # Build output (generated)
├── .github/                 # GitHub workflows
├── wiki/                    # Documentation
├── Dockerfile               # Docker configuration
├── package.json             # Dependencies
├── tsconfig.json            # TypeScript config
├── vite.config.ts           # Vite config
├── tailwind.config.js       # Tailwind config
├── react-router.config.ts   # React Router config
└── README.md                # Main readme
```

## 🎯 Core Directories

### `/app`

The main application directory containing all source code.

**Key Files:**

- `root.tsx` - Root layout with navigation and theme
- `routes.ts` - Route definitions
- `app.css` - Global styles and CSS variables

### `/app/templates`

The template system - the heart of Stronzi.

```
templates/
├── types.ts                 # TypeScript types
├── index.ts                 # Template registry
└── TemplateSanremoStory.tsx # Example template
```

**Files:**

**`types.ts`**

```tsx
// Core type definitions
export interface FieldDef<T> {
  key: keyof T;
  label: string;
  type: 'text' | 'textarea' | 'number';
  placeholder?: string;
}

export interface TemplateDefinition<T> {
  id: string;
  name: string;
  component: React.FC<T>;
  defaultProps: T;
  fields: Array<FieldDef<T>>;
}
```

**`index.ts`**

```tsx
// Central template registry
import { TemplateDefinition } from './types';
import TemplateSanremoStory, { ... } from './TemplateSanremoStory';

const templates: TemplateDefinition<any>[] = [
  {
    id: 'sanremo-story',
    name: 'Sanremo Story',
    component: TemplateSanremoStory,
    defaultProps: sanremoDefaults,
    fields: sanremoFields
  }
];

export { templates };
```

**Template Files** (e.g., `TemplateSanremoStory.tsx`)

- Props interface
- Default values
- Field definitions
- React component (1080×1920)

### `/app/routes`

React Router 7 file-based routing.

```
routes/
├── home.tsx                 # Landing page (/)
├── generate.tsx             # Generator (/generate)
├── preview-gallery.tsx      # Gallery (/preview)
└── preview.$templateId.tsx  # Single preview (/preview/:id)
```

**Route Mapping:**

- `/` → `home.tsx`
- `/generate` → `generate.tsx`
- `/preview` → `preview-gallery.tsx`
- `/preview/:templateId` → `preview.$templateId.tsx`

### `/app/utils`

Utility functions and helpers.

**`exportImage.ts`**

```tsx
import { toPng } from 'html-to-image';

export async function exportNodeToPng(node: HTMLElement, filename: string): Promise<void> {
  const dataUrl = await toPng(node, {
    width: 1080,
    height: 1920,
    pixelRatio: 1
  });

  // Download logic
}
```

### `/app/welcome`

Welcome/onboarding components.

```
welcome/
└── welcome.tsx              # Welcome screen component
```

## 🏗️ Build Output

### `/build` (Generated)

Created by `npm run build`:

```
build/
├── client/                  # Client-side bundle
│   ├── index.html          # Entry HTML
│   ├── assets/             # JS, CSS, images
│   └── manifest.json       # Asset manifest
└── server/                  # Server-side code
    └── index.js            # SSR server
```

**Client Bundle:**

- Optimized for static hosting
- Can be deployed to S3, Netlify, etc.
- Contains all assets and hydration code

**Server Bundle:**

- Node.js server for SSR
- Used by `npm run start`
- Can be deployed to Node.js platforms

## ⚙️ Configuration Files

### `package.json`

Project dependencies and scripts.

**Key Scripts:**

```json
{
  "dev": "react-router dev", // Development server
  "build": "react-router build", // Production build
  "start": "react-router-serve ./build/server/index.js", // Production server
  "typecheck": "react-router typegen && tsc" // Type checking
}
```

**Dependencies:**

- **React 19** - UI framework
- **React Router 7** - Routing and SSR
- **TypeScript 5** - Type safety
- **Vite 7** - Build tool
- **Tailwind CSS 4** - Styling
- **html-to-image** - PNG export
- **fast-average-color** - Color utilities

### `tsconfig.json`

TypeScript configuration.

**Key Settings:**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true
  }
}
```

### `vite.config.ts`

Vite build configuration.

```tsx
import { vitePlugin as remix } from '@react-router/dev';
import { defineConfig } from 'vite';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [remix(), tsconfigPaths()]
});
```

### `tailwind.config.js`

Tailwind CSS configuration with custom design system.

**Key Configuration:**

```js
export default {
  content: ['./app/**/*.{js,jsx,ts,tsx}'],
  darkMode: 'media',
  theme: {
    extend: {
      colors: {
        'sand': 'var(--color-sand)',
        'sea': 'var(--color-sea)',
        // ... custom colors
      },
      fontFamily: {
        display: ['Cabinet Grotesk', ...],
        sans: ['Plus Jakarta Sans', ...]
      }
    }
  }
};
```

### `react-router.config.ts`

React Router configuration.

```tsx
import type { Config } from '@react-router/dev/config';

export default {
  // React Router config
} satisfies Config;
```

## 🐳 Docker Configuration

### `Dockerfile`

Multi-stage build for optimal image size:

```dockerfile
# Stage 1: Install dev dependencies
FROM node:20-alpine AS development-dependencies-env
# ...

# Stage 2: Install prod dependencies
FROM node:20-alpine AS production-dependencies-env
# ...

# Stage 3: Build application
FROM node:20-alpine AS build-env
# ...

# Stage 4: Final production image
FROM node:20-alpine
# ...
```

## 🔄 CI/CD

### `.github/workflows/deploy.yml`

Automated deployment to AWS:

**Workflow:**

1. Checkout code
2. Setup Node.js 22
3. Configure AWS credentials
4. Install dependencies
5. Build application
6. Sync to S3
7. Invalidate CloudFront

## 📁 Static Assets

### `/public`

Static files served as-is:

- Images
- Fonts
- Icons
- Other assets

**Access in code:**

```tsx
<img src='/logo.png' alt='Logo' />
```

## 🗂️ File Naming Conventions

### React Components

- **PascalCase** for components: `TemplateMyStory.tsx`
- **camelCase** for utilities: `exportImage.ts`
- **kebab-case** for routes: `preview-gallery.tsx`

### Routes

- **Files** use kebab-case: `preview-gallery.tsx`
- **Dynamic segments** use `$`: `preview.$templateId.tsx`
- **Layout routes** use `_`: `_layout.tsx` (if needed)

## 📊 Data Flow

### Template Generation Flow

```
1. User selects template (generate.tsx)
   ↓
2. Template definition loaded (templates/index.ts)
   ↓
3. Form generated from fields (generate.tsx)
   ↓
4. User edits values
   ↓
5. Component renders with values (Template component)
   ↓
6. Export button clicked
   ↓
7. html-to-image captures (utils/exportImage.ts)
   ↓
8. PNG downloaded
```

### Route Flow

```
URL requested
   ↓
root.tsx (layout with nav)
   ↓
Route component (home, generate, preview)
   ↓
Template components (if applicable)
   ↓
Rendered page
```

## 🎨 Style Architecture

### CSS Layers

1. **Base** - CSS reset and defaults
2. **Components** - Component-specific styles
3. **Utilities** - Tailwind utilities

### Style Priority

1. Tailwind utilities (highest)
2. Component CSS
3. Global CSS (`app.css`)
4. Browser defaults (lowest)

## 🔍 Import Paths

### Absolute Imports

Configured via `vite-tsconfig-paths`:

```tsx
// Instead of: import { templates } from '../../templates';
import { templates } from '~/templates';

// ~ maps to /app
```

## 📚 Related Documentation

- **[Configuration](Configuration.md)** - Detailed config guides
- **[Type System](Type-System.md)** - TypeScript patterns
- **[Creating Templates](Creating-Templates.md)** - Template development

---

[← Back to Wiki Home](Home.md) | [Next: API Reference →](API-Reference.md)
