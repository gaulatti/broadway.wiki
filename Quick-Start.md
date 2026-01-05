# Quick Start

Get up and running with Stronzi in 5 minutes! This guide assumes you've already completed the [Installation Guide](Installation-Guide.md).

## 🚀 Start the Development Server

```bash
npm run dev
```

Open your browser to `http://localhost:5173`

## 🎯 Your First Template

### 1. Navigate to the Generator

Click **"Start Generating"** on the home page, or go directly to `/generate`

### 2. Select a Template

Use the dropdown menu to select a template (e.g., "Sanremo Story")

### 3. Customize the Fields

Edit the form fields on the left:

- **Text fields** - Type your content
- **Image URLs** - Paste image links
- **Textarea** - Enter longer text
- **Numbers** - Adjust numeric values

### 4. Preview Changes

Watch the preview on the right update in real-time as you type.

### 5. Export Your Template

Click **"Export PNG"** to download a perfect 1080×1920 image.

## 🖼️ Browse the Gallery

### View All Templates

Navigate to `/preview` to see all available templates with sample data.

### View Individual Template

Click any template in the gallery to view it full-size at `/preview/:templateId`

## 🛠️ Create Your First Custom Template

### Step 1: Create the Template File

Create `app/templates/TemplateHello.tsx`:

```tsx
import React from 'react';
import type { FieldDef } from './types';

export interface HelloProps {
  name: string;
  message: string;
}

export const defaultProps: HelloProps = {
  name: 'World',
  message: 'Hello!'
};

export const fields: Array<FieldDef<HelloProps>> = [
  { key: 'name', label: 'Name', type: 'text' },
  { key: 'message', label: 'Message', type: 'text' }
];

const TemplateHello: React.FC<HelloProps> = ({ name, message }) => (
  <div className='w-[1080px] h-[1920px] bg-sea flex flex-col items-center justify-center text-white'>
    <h1 className='font-display text-9xl mb-8'>{message}</h1>
    <p className='text-6xl'>{name}</p>
  </div>
);

export default TemplateHello;
```

### Step 2: Register the Template

Edit `app/templates/index.ts`:

```tsx
import TemplateHello, { defaultProps as helloDefaults, fields as helloFields, type HelloProps } from './TemplateHello';

// Add to the templates array
const templates: TemplateDefinition<any>[] = [
  {
    id: 'hello',
    name: 'Hello Template',
    component: TemplateHello,
    defaultProps: helloDefaults,
    fields: helloFields
  }
  // ... other templates
];
```

### Step 3: Test Your Template

1. Save the files
2. The dev server will hot-reload
3. Go to `/generate`
4. Select "Hello Template" from the dropdown
5. Customize and export!

## 📐 Template Dimensions

All templates must be **1080 pixels wide × 1920 pixels tall** to match Instagram/Facebook Story dimensions.

```tsx
<div className='w-[1080px] h-[1920px]'>{/* Your template content */}</div>
```

## 🎨 Using the Design System

Stronzi includes a custom color palette via Tailwind CSS:

```tsx
{/* Background colors */}
<div className="bg-sand">Light background</div>
<div className="bg-sea">Primary color</div>
<div className="bg-deep-sea">Dark background</div>

{/* Text colors */}
<p className="text-dusk">Primary text</p>
<p className="text-desert">Accent text</p>

{/* Fonts */}
<h1 className="font-display">Display heading</h1>
<p className="font-sans">Body text</p>
```

See the [Design System](Design-System.md) guide for the complete palette.

## 🔥 Hot Reload

Changes to your code will automatically reload:

- **Template components** - Instant preview updates
- **Styles** - Tailwind classes update live
- **Routes** - Navigation updates automatically

## 📦 Build for Production

When you're ready to deploy:

```bash
npm run build
```

This creates optimized bundles in the `build/` directory.

Start the production server locally:

```bash
npm run start
```

## 🌐 View the Live Demo

See Stronzi in action: [https://stronzi.gaulatti.com](https://stronzi.gaulatti.com)

## 📚 Next Steps

Now that you're up and running:

- **[User Guide](User-Guide.md)** - Learn all the features
- **[Creating Templates](Creating-Templates.md)** - Advanced template development
- **[Design System](Design-System.md)** - Master the styling system
- **[Project Structure](Project-Structure.md)** - Understand the codebase

## 💡 Tips

- Use the **preview panel** to check your designs as you code
- **Export frequently** to test the final PNG output
- **Leverage Tailwind** classes for rapid prototyping
- **Check the console** for TypeScript errors during development

---

[← Back to Installation](Installation-Guide.md) | [Next: User Guide →](User-Guide.md)
