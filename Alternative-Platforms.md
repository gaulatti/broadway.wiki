# Alternative Deployment Platforms

Deploy Stronzi to various hosting platforms beyond AWS.

## Platform Comparison

| Platform             | Type         | Pricing   | Ease       | Best For           |
| -------------------- | ------------ | --------- | ---------- | ------------------ |
| **Vercel**           | Static + SSR | Free tier | ⭐⭐⭐⭐⭐ | Quick deploys      |
| **Netlify**          | Static       | Free tier | ⭐⭐⭐⭐⭐ | Simple static      |
| **Cloudflare Pages** | Static       | Free tier | ⭐⭐⭐⭐   | Global CDN         |
| **Heroku**           | Node.js      | $7/mo     | ⭐⭐⭐⭐   | Node apps          |
| **Render**           | Docker/Node  | Free tier | ⭐⭐⭐⭐   | Modern apps        |
| **Railway**          | Docker       | $5/mo     | ⭐⭐⭐⭐⭐ | Developer-friendly |
| **Fly.io**           | Docker       | Free tier | ⭐⭐⭐     | Edge deployment    |
| **Digital Ocean**    | Droplet/App  | $5/mo     | ⭐⭐⭐     | Full control       |

## Vercel

Perfect for React Router applications with automatic builds.

### Deployment

**1. Connect GitHub repository**

1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click "New Project"
4. Import your repository

**2. Configure build settings**

Vercel auto-detects React Router:

- **Framework:** React Router
- **Build Command:** `npm run build`
- **Output Directory:** `build/client`
- **Install Command:** `npm install`

**3. Deploy**

Click "Deploy" - Done!

### vercel.json

Optional configuration:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "build/client",
  "devCommand": "npm run dev",
  "routes": [
    {
      "src": "/assets/(.*)",
      "dest": "/assets/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

### Environment Variables

In Vercel dashboard:

Settings → Environment Variables

```
VITE_APP_NAME=Stronzi
VITE_API_URL=https://api.example.com
```

### Custom Domain

1. Domains → Add
2. Enter domain name
3. Add DNS records
4. Wait for propagation

### CLI Deployment

```bash
npm install -g vercel
vercel login
vercel
```

## Netlify

Great for static hosting with powerful features.

### Deployment

**Option 1: Git Integration**

1. Go to [netlify.com](https://netlify.com)
2. "New site from Git"
3. Connect repository
4. Configure:
   - **Build command:** `npm run build`
   - **Publish directory:** `build/client`
5. Deploy

**Option 2: Netlify CLI**

```bash
npm install -g netlify-cli
netlify login
netlify init
netlify deploy --prod
```

**Option 3: Drag and Drop**

```bash
npm run build
# Drag build/client folder to Netlify
```

### netlify.toml

```toml
[build]
  command = "npm run build"
  publish = "build/client"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[build.environment]
  NODE_VERSION = "20"
```

### Custom Domain

1. Domain settings → Add custom domain
2. Configure DNS:
   - `A` record: `75.2.60.5`
   - Or `CNAME`: `yoursite.netlify.app`

### Forms & Functions

Netlify supports forms and serverless functions if needed later.

## Cloudflare Pages

Fast global CDN with generous free tier.

### Deployment

**1. Connect repository**

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Connect GitHub
3. Select repository

**2. Configure build**

- **Framework:** React
- **Build command:** `npm run build`
- **Build output directory:** `build/client`
- **Root directory:** `/`

**3. Deploy**

Automatic on every push to main.

### wrangler.toml

For Cloudflare Workers (if needed):

```toml
name = "stronzi"
type = "webpack"
account_id = "your-account-id"
workers_dev = true
route = ""
zone_id = ""

[site]
bucket = "./build/client"
entry-point = "workers-site"
```

### Custom Domain

1. Add domain in Cloudflare
2. Pages → Custom domains → Add
3. DNS automatically configured

## Heroku

Traditional platform for Node.js apps.

### Deployment

**1. Install Heroku CLI**

```bash
brew install heroku/brew/heroku
heroku login
```

**2. Create app**

```bash
heroku create stronzi
```

**3. Deploy**

```bash
git push heroku main
```

### Procfile

Create `Procfile`:

```
web: npm run start
```

### heroku.json

```json
{
  "buildpacks": [
    {
      "url": "heroku/nodejs"
    }
  ]
}
```

### Environment Variables

```bash
heroku config:set NODE_ENV=production
heroku config:set PORT=3000
```

### Custom Domain

```bash
heroku domains:add stronzi.yourdomain.com
```

Add DNS CNAME:

```
stronzi.yourdomain.com → yourapp.herokuapp.com
```

## Render

Modern platform with Docker and static site support.

### Deployment

**Option 1: Static Site**

1. Connect GitHub repository
2. Select "Static Site"
3. Build command: `npm run build`
4. Publish directory: `build/client`
5. Deploy

**Option 2: Web Service (Node.js)**

1. Select "Web Service"
2. Runtime: Node
3. Build command: `npm install && npm run build`
4. Start command: `npm run start`
5. Deploy

**Option 3: Docker**

1. Select "Web Service"
2. Runtime: Docker
3. Uses your Dockerfile
4. Deploy

### render.yaml

```yaml
services:
  - type: web
    name: stronzi
    env: node
    buildCommand: npm install && npm run build
    startCommand: npm run start
    envVars:
      - key: NODE_ENV
        value: production
```

### Custom Domain

1. Settings → Custom Domain
2. Add domain
3. Configure DNS CNAME

## Railway

Developer-friendly platform with excellent DX.

### Deployment

**1. Install Railway CLI**

```bash
npm install -g @railway/cli
railway login
```

**2. Initialize project**

```bash
railway init
```

**3. Deploy**

```bash
railway up
```

Or connect GitHub for auto-deploys.

### railway.json

```json
{
  "build": {
    "builder": "NIXPACKS",
    "buildCommand": "npm run build"
  },
  "deploy": {
    "startCommand": "npm run start",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

### Environment Variables

```bash
railway variables set NODE_ENV=production
```

Or in Railway dashboard.

### Custom Domain

1. Railway dashboard
2. Settings → Domains
3. Add custom domain
4. Configure DNS

## Fly.io

Deploy to edge locations worldwide.

### Deployment

**1. Install flyctl**

```bash
brew install flyctl
fly auth login
```

**2. Launch app**

```bash
fly launch
```

Creates `fly.toml`:

```toml
app = "stronzi"
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[env]
  NODE_ENV = "production"

[[services]]
  internal_port = 3000
  protocol = "tcp"

  [[services.ports]]
    port = 80
    handlers = ["http"]

  [[services.ports]]
    port = 443
    handlers = ["tls", "http"]

[[services.http_checks]]
  interval = "30s"
  timeout = "5s"
  grace_period = "10s"
  method = "GET"
  path = "/"
```

**3. Deploy**

```bash
fly deploy
```

### Secrets

```bash
fly secrets set API_KEY=your-secret
```

### Custom Domain

```bash
fly certs add stronzi.yourdomain.com
```

Configure DNS:

```
CNAME: stronzi.yourdomain.com → stronzi.fly.dev
```

## Digital Ocean App Platform

Simple platform with good pricing.

### Deployment

**1. Connect GitHub**

1. Go to [cloud.digitalocean.com](https://cloud.digitalocean.com)
2. Apps → Create App
3. Connect GitHub repository

**2. Configure**

- **Type:** Web Service
- **Build Command:** `npm run build`
- **Run Command:** `npm run start`
- **HTTP Port:** 3000

**3. Deploy**

Automatic on git push.

### .do/app.yaml

```yaml
name: stronzi
services:
  - name: web
    build_command: npm run build
    run_command: npm run start
    environment_slug: node-js
    instance_count: 1
    instance_size_slug: basic-xxs
    http_port: 3000
    routes:
      - path: /
```

### Custom Domain

1. Settings → Domains
2. Add domain
3. Configure DNS

## Static Hosting Options

For **client-only** deployments (`build/client/`):

### GitHub Pages

```bash
npm install -g gh-pages

# Add to package.json
"scripts": {
  "deploy": "npm run build && gh-pages -d build/client"
}

npm run deploy
```

### Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting

# firebase.json
{
  "hosting": {
    "public": "build/client",
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}

firebase deploy
```

### Surge.sh

```bash
npm install -g surge

npm run build
cd build/client
surge
```

## Comparison Matrix

### Features

| Platform   | SSL | CDN | Auto-deploy | Docker | Price     |
| ---------- | --- | --- | ----------- | ------ | --------- |
| Vercel     | ✅  | ✅  | ✅          | ❌     | Free tier |
| Netlify    | ✅  | ✅  | ✅          | ❌     | Free tier |
| Cloudflare | ✅  | ✅  | ✅          | ❌     | Free tier |
| Heroku     | ✅  | ❌  | ✅          | ✅     | $7/mo     |
| Render     | ✅  | ✅  | ✅          | ✅     | Free tier |
| Railway    | ✅  | ✅  | ✅          | ✅     | $5/mo     |
| Fly.io     | ✅  | ✅  | ✅          | ✅     | Free tier |

### Performance

| Platform   | Cold Start | Build Time | Regions      |
| ---------- | ---------- | ---------- | ------------ |
| Vercel     | ~0s        | Fast       | Global       |
| Netlify    | ~0s        | Fast       | Global       |
| Cloudflare | ~0s        | Fast       | 275+         |
| Heroku     | ~30s       | Medium     | US, EU       |
| Render     | ~2s        | Fast       | US, EU, Asia |
| Railway    | ~5s        | Fast       | US, EU       |
| Fly.io     | ~1s        | Fast       | 30+ regions  |

## Recommendations

### For Stronzi

**Best overall:** Vercel

- Optimized for React Router
- Automatic setup
- Great DX
- Free tier sufficient

**Best CDN:** Cloudflare Pages

- 275+ edge locations
- Unlimited bandwidth
- Fast global delivery

**Best control:** Railway

- Simple Docker deployment
- Good developer experience
- Affordable pricing

**Best free tier:** Netlify

- Generous limits
- Simple setup
- Good features

### Current Setup (AWS S3 + CloudFront)

**Advantages:**

- Full control
- Low cost at scale
- Industry standard
- Flexible configuration

**Disadvantages:**

- More complex setup
- Manual deployment workflow (automated with GitHub Actions)
- Requires AWS knowledge

## Migration Guide

### From AWS to Vercel

1. Connect GitHub to Vercel
2. Import repository
3. Deploy (automatic configuration)
4. Update DNS to Vercel
5. Done!

### From AWS to Netlify

1. Connect GitHub to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `build/client`
4. Deploy
5. Update DNS

### From Docker to Serverless

1. Choose platform (Vercel/Netlify)
2. Remove Docker-specific code (if any)
3. Deploy as static/SSR app
4. Update environment variables

---

[← Back to AWS Deployment](AWS-Deployment.md) | [Return to Wiki Home](Home.md)
