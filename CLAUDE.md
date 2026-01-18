# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Mission Prep Mockups is a SvelteKit application demonstrating two distinct approaches to preparing short-term missionaries for their assignments. Built with Svelte 5, the application showcases:

1. **Learning System Approach**: Sequential, gated curriculum with progress tracking
2. **Resource Toolbox Approach**: On-demand, searchable resource library for field use

## Development Commands

```bash
# Start development server
npm run dev
# or: npm run dev -- --open (opens browser)

# Type checking (always run before committing)
npm run check

# Type checking with watch mode
npm run check:watch

# Build for production
npm run build

# Preview production build
npm run preview
```

## Architecture

### Framework & Version
- **SvelteKit 2** with **Svelte 5** (uses Svelte 5 runes syntax: `$state`, `$props`, `$derived`)
- TypeScript with strict mode enabled
- Vite for build tooling

### Route Structure

The app uses SvelteKit's file-based routing with a shared layout:

```
src/routes/
├── +layout.svelte          # Global layout with navigation header
├── +page.svelte            # Home page comparing both approaches
├── learning/               # Learning System approach
│   ├── +page.svelte       # Module dashboard with tier-based progression
│   ├── module/            # Basic module detail view
│   └── module-enhanced/   # Enhanced module with interactive elements
└── toolbox/               # Resource Toolbox approach
    ├── +page.svelte       # Searchable/filterable tool library
    └── tool/              # Individual tool detail view
```

### Styling Approach

All components use **scoped CSS** within `<style>` blocks—no external CSS frameworks. The design system uses:
- Gradient color scheme: `#667eea` (blue) to `#764ba2` (purple)
- Responsive design with mobile breakpoints at 768px
- Glassmorphism effects (`backdrop-filter: blur()`)

### Key Patterns

**Svelte 5 Runes**:
- Use `let variable = $state(initialValue)` for reactive state
- Use `let { propName } = $props()` for component props
- Use `{@render children()}` for slot content in layouts

**Data Management**:
- All data is currently hardcoded in component `<script>` sections
- No external API calls or database connections
- Mock user data and progress tracking

**Navigation**:
- Uses `$app/stores` (`page` store) for active route detection
- Navigation links in `+layout.svelte` shared across all routes

## Component Organization

Large mockup components (500-1000+ lines) are self-contained in route files with:
1. Hardcoded data arrays at the top of `<script>` section
2. Complex UI markup with multiple sections
3. Extensive scoped styles

When modifying existing pages, maintain the pattern of keeping data, markup, and styles in the same file.

## Path Aliases

- `$lib/*` → `src/lib/*` (configured by SvelteKit)
- `$app/*` → SvelteKit internal modules (stores, navigation, etc.)

## Notable Implementation Details

**Learning System (`/learning`)**:
- Modules organized in tiers with completion tracking
- Progress visualization with SVG circular progress indicator
- Module locking/unlocking based on prerequisites
- Time estimates for each module

**Resource Toolbox (`/toolbox`)**:
- Category-based filtering with active state management
- Live search across tool titles, descriptions, and tags
- Popular/recommended tool highlighting
- Quick-access contact information cards

## Type Checking

Always run `npm run check` before commits. The project uses strict TypeScript with:
- `strict: true`
- `checkJs: true` (JavaScript files are also checked)
- Path resolution via bundler mode
