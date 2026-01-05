# Installation Guide

This guide will help you set up Stronzi on your local machine for development or testing.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

- **Node.js** - Version 20 or higher
  - Download from [nodejs.org](https://nodejs.org/)
  - Verify installation: `node --version`
- **Package Manager** - Choose one:
  - **npm** (comes with Node.js)
  - **pnpm** - `npm install -g pnpm`
  - **bun** - See [bun.sh](https://bun.sh/)

### Optional Tools

- **Git** - For cloning the repository
- **Docker** - For containerized deployment (optional)
- **VS Code** - Recommended code editor

## Installation Steps

### 1. Clone the Repository

```bash
git clone <repository-url>
cd stronzi
```

Or download and extract the source code if you don't have Git.

### 2. Install Dependencies

Using npm:

```bash
npm install
```

Using pnpm:

```bash
pnpm install
```

Using bun:

```bash
bun install
```

This will install all dependencies listed in `package.json`, including:

- React 19
- React Router 7
- TypeScript 5
- Vite 7
- Tailwind CSS 4
- html-to-image
- fast-average-color

### 3. Verify Installation

Check that everything is installed correctly:

```bash
npm run typecheck
```

This should complete without errors.

## Development Environment

### Start the Development Server

```bash
npm run dev
```

The application will start with:

- Hot Module Replacement (HMR) enabled
- TypeScript checking in watch mode
- Tailwind CSS compilation
- Available at `http://localhost:5173`

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Create production build
- `npm run start` - Start production server
- `npm run typecheck` - Run TypeScript type checking

## Configuration

### Environment Setup

Stronzi works out of the box without additional configuration. However, you can customize:

1. **Port** - The dev server runs on port 5173 by default
   - Modify in `vite.config.ts` if needed

2. **Base URL** - For deployment to subdirectories
   - Configure in `vite.config.ts`

3. **Tailwind** - Custom colors and theme
   - Edit `tailwind.config.js`
   - Modify CSS variables in `app/app.css`

### IDE Setup

#### VS Code (Recommended)

Install these extensions:

- **TypeScript and JavaScript Language Features** (built-in)
- **Tailwind CSS IntelliSense**
- **Prettier** - Code formatter
- **ESLint** (if configured)

#### WebStorm

- TypeScript support is built-in
- Enable Tailwind CSS support in settings

## Troubleshooting

### Common Issues

**Port already in use:**

```bash
# Kill the process using port 5173
lsof -ti:5173 | xargs kill
```

**Node version mismatch:**

```bash
# Check your Node version
node --version

# Should be 20.x or higher
# Use nvm to switch versions if needed
nvm use 20
```

**Module not found errors:**

```bash
# Clear cache and reinstall
rm -rf node_modules
rm package-lock.json
npm install
```

**TypeScript errors:**

```bash
# Regenerate route types
npm run typecheck
```

### Build Issues

If you encounter build errors:

1. Ensure all dependencies are installed
2. Clear the build cache: `rm -rf build`
3. Clear Vite cache: `rm -rf node_modules/.vite`
4. Rebuild: `npm run build`

## Next Steps

Once installation is complete:

1. Read the [Quick Start](Quick-Start.md) guide
2. Explore the [Project Structure](Project-Structure.md)
3. Try the [User Guide](User-Guide.md) to learn how to use the app
4. Start [Creating Templates](Creating-Templates.md)

---

[← Back to Wiki Home](Home.md) | [Next: Quick Start →](Quick-Start.md)
