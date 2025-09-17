# Sample TypeScript UI - Next.js Application

This is a Next.js 15.5.3 TypeScript application bootstrapped with `create-next-app`. It uses React 19.1.0, TailwindCSS 4, and modern Next.js App Router architecture. The application is a single-page web app that can be deployed to Vercel or any Node.js hosting platform.

**Always reference these instructions first and fallback to search or bash commands only when you encounter unexpected information that does not match the info here.**

## Working Effectively

### Bootstrap, Build, and Test the Repository
- Check Node.js version: `node --version` (requires Node.js 18+ - validated with v20.19.5)
- Check npm version: `npm --version` (validated with npm 10.8.2)
- Install dependencies: `npm install` -- takes ~12 seconds. Set timeout to 60+ seconds for safety.
- Build the application: `npm run build` -- takes 20-30 seconds. NEVER CANCEL. Set timeout to 120+ seconds.
- Run TypeScript type checking: `npx tsc --noEmit` -- takes ~2 seconds. Set timeout to 30+ seconds.
- Run linting: `npm run lint` -- takes <1 second. Set timeout to 30+ seconds.

### Run the Application
- **Development mode**: `npm run dev` -- starts in ~1.6 seconds at http://localhost:3000
- **Production mode**: 
  - First run: `npm run build` (required before production start)
  - Then run: `npm run start` -- starts in ~0.6 seconds at http://localhost:3000

### Build Time Expectations
- **NEVER CANCEL** build commands. Build times can vary:
  - Clean build (no cache): 25-30 seconds
  - Incremental build (with cache): 15-25 seconds
  - Always set timeout to 120+ seconds minimum for builds

## Validation

### Mandatory Validation Steps
- **Always build and test your changes**: Run `npm run build` and `npm run dev` after making code changes
- **Always run the linter**: Execute `npm run lint` before committing - the build will fail if linting errors exist
- **Always check TypeScript**: Run `npx tsc --noEmit` to catch type errors early
- **Always test the application**: Open http://localhost:3000 and verify the page loads correctly

### End-to-End User Scenario Testing
When making changes, ALWAYS test this complete scenario:
1. Start development server: `npm run dev`
2. Navigate to http://localhost:3000 in browser
3. Verify the Next.js homepage displays with:
   - Next.js logo
   - "Get started by editing src/app/page.tsx" text
   - "Deploy now" and "Read our docs" buttons
   - Footer links (Learn, Examples, Go to nextjs.org)
4. Test hot reloading by making a small change to `src/app/page.tsx`
5. Verify the change appears immediately without manual refresh

### Production Validation
For production changes:
1. Build: `npm run build`
2. Start production server: `npm run start`
3. Test the same scenario as above at http://localhost:3000
4. Verify performance and functionality match development

## Common Tasks

### Available npm Scripts
```bash
npm run dev      # Start development server
npm run build    # Build for production  
npm run start    # Start production server (requires build first)
npm run lint     # Run ESLint
```

### TypeScript Commands
```bash
npx tsc --noEmit    # Type check without emitting files
npx tsc --watch     # Watch mode type checking
```

### Key Files and Their Purpose
- `src/app/page.tsx` - Main homepage component
- `src/app/layout.tsx` - Root layout with metadata and font setup
- `src/app/globals.css` - Global CSS with TailwindCSS imports
- `package.json` - Dependencies and scripts
- `tsconfig.json` - TypeScript configuration
- `next.config.ts` - Next.js configuration
- `eslint.config.mjs` - ESLint configuration
- `postcss.config.mjs` - PostCSS configuration for TailwindCSS

### Dependency Information
- **Runtime**: React 19.1.0, Next.js 15.5.3
- **Styling**: TailwindCSS 4 with PostCSS
- **Fonts**: Geist and Geist Mono (auto-loaded via next/font)
- **Linting**: ESLint with Next.js rules
- **TypeScript**: v5 with strict mode enabled

## Troubleshooting

### Common Issues and Solutions
- **Build cache issues**: Delete `.next` folder and rebuild: `rm -rf .next && npm run build`
- **Type errors**: Always run `npx tsc --noEmit` to check before building
- **Linting errors**: Run `npm run lint` and fix issues before committing
- **Port conflicts**: If localhost:3000 is busy, Next.js will auto-select next available port
- **Production start fails**: Ensure you run `npm run build` before `npm run start`

### Commands That Do NOT Work
- No test scripts available (package.json has no test commands)
- No format/prettier scripts available  
- No custom build scripts beyond the standard Next.js commands

## Repository Structure Output
```
ls -la [repo-root]
.git
.gitignore  
README.md
eslint.config.mjs
next.config.ts
package-lock.json
package.json
postcss.config.mjs
public/
src/
tsconfig.json
```

### package.json Content
```json
{
  "name": "my-app",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build", 
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "react": "19.1.0",
    "react-dom": "19.1.0", 
    "next": "15.5.3"
  },
  "devDependencies": {
    "typescript": "^5",
    "@types/node": "^20",
    "@types/react": "^19", 
    "@types/react-dom": "^19",
    "@tailwindcss/postcss": "^4",
    "tailwindcss": "^4",
    "eslint": "^9",
    "eslint-config-next": "15.5.3",
    "@eslint/eslintrc": "^3"
  }
}
```

### src/ Directory Structure
```
src/
├── app/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
```