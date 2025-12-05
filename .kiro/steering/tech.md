# Technology Stack

## Core Framework

- **Next.js 16.0.7** (App Router)
- **React 19.2.0**
- **TypeScript 5**

## Styling

- **Tailwind CSS 4** with PostCSS
- Custom color scheme: `rhos-fg` (#19FF17), `rhos-bg` (#000000)
- Custom font family: `retro` (VT323 from Google Fonts)

## Development Tools

- ESLint with Next.js config
- TypeScript strict mode enabled
- Path aliases: `@/*` maps to project root

## Common Commands

```bash
# Development server (runs on http://localhost:3000)
npm run dev

# Production build
npm run build

# Start production server
npm start

# Lint code
npm run lint
```

## TypeScript Configuration

- Target: ES2017
- Strict mode enabled
- Module resolution: bundler
- JSX: react-jsx (React 19 automatic runtime)

## Project Conventions

- Use TypeScript for all new files (.ts, .tsx)
- Follow Next.js App Router conventions
- Use Tailwind utility classes for styling
- Maintain retro CRT aesthetic in all UI components
