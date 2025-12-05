# Project Structure

## Directory Organization

```
retro-horror-os/
├── app/                    # Next.js App Router directory
│   ├── layout.tsx         # Root layout with metadata
│   ├── page.tsx           # Home page component
│   ├── globals.css        # Global styles and Tailwind imports
│   └── favicon.ico        # Site favicon
├── public/                # Static assets
├── .next/                 # Next.js build output (generated)
├── node_modules/          # Dependencies (generated)
├── next.config.ts         # Next.js configuration
├── tailwind.config.ts     # Tailwind CSS configuration
├── tsconfig.json          # TypeScript configuration
├── postcss.config.mjs     # PostCSS configuration
├── eslint.config.mjs      # ESLint configuration
└── package.json           # Project dependencies and scripts
```

## Key Conventions

### App Router Structure

- Use `app/` directory for all routes and pages
- `layout.tsx` defines the root HTML structure and metadata
- `page.tsx` files define route content
- `globals.css` contains global styles and Tailwind imports

### Styling Approach

- Tailwind utility classes are preferred
- Custom theme colors defined in `tailwind.config.ts`
- Global CSS effects (text-shadow, cursor) in `globals.css`
- VT323 font imported via Google Fonts CDN

### File Naming

- React components: PascalCase with `.tsx` extension
- Configuration files: kebab-case with appropriate extension
- Use TypeScript for all new code files

### Path Aliases

- `@/*` resolves to project root for cleaner imports
