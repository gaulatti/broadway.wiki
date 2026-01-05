# Building for Production

Learn how to create optimized production builds of Stronzi.

## Quick Build

```bash
npm run build
```

This creates optimized bundles in the `build/` directory.

## Build Output

### Directory Structure

```
build/
├── client/              # Client-side bundle (static files)
│   ├── index.html      # Entry HTML file
│   ├── assets/         # JavaScript, CSS, images
│   │   ├── entry.client-*.js
│   │   ├── root-*.css
│   │   ├── *.js        # Route chunks
│   │   └── manifest-*.js
│   └── ...
└── server/             # Server-side code
    └── index.js        # SSR server entry
```

### Client Bundle

The `/build/client` directory contains:

**HTML:**

- `index.html` - Main entry point

**JavaScript:**

- Entry chunks (code splitting)
- Route-based chunks
- Vendor chunks (React, React Router, etc.)
- Asset manifest

**CSS:**

- Compiled Tailwind CSS
- Component styles
- Minified and optimized

**Assets:**

- Images
- Fonts
- Other static files

### Server Bundle

The `/build/server` directory contains:

- `index.js` - Node.js server for SSR
- Request handler
- Route manifest
- Server-side rendering logic

## Build Configuration

### Vite Configuration

Defined in `vite.config.ts`:

```tsx
import { vitePlugin as remix } from '@react-router/dev';
import { defineConfig } from 'vite';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [remix(), tsconfigPaths()]
});
```

### Optimization Features

**Automatic:**

- Code splitting
- Tree shaking
- Minification
- Asset optimization
- CSS purging (Tailwind)
- Source maps generation

## Build Modes

### Production Build

```bash
npm run build
```

**Optimizations:**

- Minified JavaScript
- Dead code elimination
- CSS optimization
- Asset fingerprinting
- Compression-ready

### Development Build

```bash
npm run dev
```

**Features:**

- Fast refresh
- Source maps
- No minification
- Verbose errors
- Hot module replacement

## Environment Variables

### Build-time Variables

Create `.env.production`:

```env
VITE_APP_NAME=Stronzi
VITE_API_URL=https://api.example.com
VITE_ANALYTICS_ID=UA-XXXXX-X
```

**Access in code:**

```tsx
const appName = import.meta.env.VITE_APP_NAME;
const apiUrl = import.meta.env.VITE_API_URL;
```

**Important:** Variables must start with `VITE_` to be exposed to client code.

### Runtime Variables

For Node.js server (SSR):

```bash
PORT=3000 npm run start
```

## Asset Optimization

### Images

**Optimization tips:**

- Use WebP format when possible
- Compress images before adding to project
- Use appropriate dimensions
- Consider lazy loading

**Tools:**

- [Squoosh](https://squoosh.app/)
- [ImageOptim](https://imageoptim.com/)
- `vite-plugin-image-optimizer` (can be added)

### Fonts

**Current setup:**

- Loaded from Google Fonts CDN
- Automatically optimized

**For self-hosting:**

1. Download font files
2. Place in `/public/fonts`
3. Update `app.css` with `@font-face`

### CSS

**Tailwind purging:**

- Automatically removes unused CSS
- Configured in `tailwind.config.js`
- Based on `content` glob patterns

**Current config:**

```js
content: ['./app/**/*.{js,jsx,ts,tsx}'];
```

## Bundle Analysis

### Analyze Bundle Size

Install bundle analyzer:

```bash
npm install --save-dev rollup-plugin-visualizer
```

Update `vite.config.ts`:

```tsx
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [remix(), tsconfigPaths(), visualizer({ open: true })]
});
```

Build and view:

```bash
npm run build
# Opens visualization in browser
```

### Reduce Bundle Size

**Strategies:**

1. **Code splitting**
   - Already automatic with React Router

2. **Lazy loading**

   ```tsx
   const LazyComponent = lazy(() => import('./Component'));
   ```

3. **Tree shaking**
   - Use ES modules
   - Import only what you need

4. **Optimize dependencies**
   - Remove unused packages
   - Use lighter alternatives

## Build Performance

### Speed Up Builds

**Use caching:**

```bash
# Vite automatically caches to:
node_modules/.vite/
```

**Clean cache if needed:**

```bash
rm -rf node_modules/.vite
```

**Parallel builds:**

Already optimized by Vite.

### Build Times

**Typical build times:**

- Development start: 1-3 seconds
- Production build: 10-30 seconds
- Rebuild (dev): < 1 second (HMR)

## Testing Production Build

### Test Locally

Build and run:

```bash
npm run build
npm run start
```

Server runs on `http://localhost:3000` by default.

### Custom Port

```bash
PORT=8080 npm run start
```

### Verify Build

**Checklist:**

- [ ] All routes load correctly
- [ ] Templates render properly
- [ ] Export functionality works
- [ ] Images load
- [ ] Fonts render
- [ ] CSS styles apply
- [ ] Dark mode works
- [ ] No console errors
- [ ] Fast load times

## Static-Only Build

For static hosting (S3, Netlify, etc.):

The `build/client/` directory is ready for static deployment:

```bash
# Upload only client directory
aws s3 sync build/client/ s3://your-bucket/

# Or with other hosts
netlify deploy --dir=build/client --prod
```

## CI/CD Integration

### GitHub Actions

Already configured in `.github/workflows/deploy.yml`:

```yaml
- name: Build the React App
  run: npm run build

- name: Upload to S3
  run: aws s3 sync build/client/ s3://${{ vars.BUCKET_NAME }}
```

### Other CI Platforms

**GitLab CI:**

```yaml
build:
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - build/
```

**CircleCI:**

```yaml
- run:
    name: Build
    command: npm run build
- store_artifacts:
    path: build/
```

## Troubleshooting

### Build Fails

**Common issues:**

**TypeScript errors:**

```bash
npm run typecheck
# Fix type errors before building
```

**Missing dependencies:**

```bash
rm -rf node_modules
npm install
```

**Out of memory:**

```bash
NODE_OPTIONS="--max-old-space-size=4096" npm run build
```

### Build Succeeds But App Broken

**Check:**

1. Console errors in browser
2. Network requests
3. Missing assets
4. Incorrect base path
5. Environment variables

**Debug:**

```bash
# Run with source maps
npm run build
npm run start
# Check browser dev tools
```

### Large Bundle Size

**Investigate:**

1. Use bundle analyzer
2. Check for duplicate dependencies
3. Remove unused imports
4. Lazy load large components
5. Optimize images

## Build Artifacts

### What to Deploy

**Static hosting (S3, Netlify):**

```
build/client/
```

**Node.js hosting (Heroku, Railway):**

```
package.json
package-lock.json
build/
```

**Docker:**

```
# Everything (Dockerfile handles it)
```

### What Not to Deploy

- `node_modules/` (install on server)
- `.env` files (use platform secrets)
- Source files (`app/`, `public/`)
- Config files (`vite.config.ts`, etc.)
- `.git/`

## Production Checklist

Before deploying:

- [ ] Run `npm run typecheck` - No errors
- [ ] Run `npm run build` - Successful
- [ ] Test locally - `npm run start`
- [ ] Check bundle size - Reasonable
- [ ] Test all routes - Working
- [ ] Test template export - Working
- [ ] Verify images load - All visible
- [ ] Check console - No errors
- [ ] Test both light/dark mode - Both work
- [ ] Mobile responsive - Looks good
- [ ] Performance - Fast load times

## Next Steps

After building:

- **[AWS Deployment](AWS-Deployment.md)** - Deploy to AWS
- **[Docker Deployment](Docker-Deployment.md)** - Containerize
- **[Alternative Platforms](Alternative-Platforms.md)** - Other hosts

---

[← Back to API Reference](API-Reference.md) | [Next: Docker Deployment →](Docker-Deployment.md)
