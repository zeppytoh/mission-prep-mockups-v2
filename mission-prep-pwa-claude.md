# Mission Prep PWA - Development Guide for Claude Code

## Project Overview

You are building a Progressive Web App (PWA) for a Christian missions organization in Japan. The app helps prepare short-term mission participants with self-paced learning modules before their arrival. The goal is to reduce staff workload while improving participant readiness.

## Target Users

**Primary Users (Learners):**
- Short-term mission participants (ages 18-65)
- Varying technical comfort levels
- Access from mobile and desktop
- May have limited bandwidth
- Need offline access after initial load
- 2 weeks to 3 months of prep time before arrival

**Secondary Users (Content Administrators):**
- Staff who create and manage learning content
- Need simple, visual content editing
- Track participant progress
- Update modules without developer help

## Core Requirements

### Functional Requirements
1. **User Authentication** - Simple email/password, no social login needed initially
2. **Personal Dashboard** - Show learning progress, next steps, deadline awareness
3. **Module System** - Tiered content (Pre-Arrival Essentials, Ministry Context, Ongoing Development)
4. **Progress Tracking** - Mark modules complete, save progress within modules
5. **Offline Access** - Core content available offline after first load
6. **Multi-Format Content** - Text, video embeds, images, downloadable PDFs
7. **Reflection Prompts** - Simple text input for journaling/application questions
8. **Admin Panel** - Content management for staff (CRUD operations on modules)
9. **Mobile-First** - Optimized for smartphone usage primarily

### Non-Functional Requirements
1. **Performance** - Fast initial load (<3s), instant navigation
2. **Accessibility** - WCAG 2.1 AA compliance minimum
3. **Internationalization** - English primary, Japanese secondary (structure for future)
4. **Security** - Secure authentication, data privacy for reflections
5. **Scalability** - Support 50-100 concurrent users initially

## Tech Stack

### Frontend
- **Framework:** SvelteKit (latest stable version)
- **Language:** TypeScript
- **Styling:** TailwindCSS + custom design tokens
- **Icons:** Lucide Svelte
- **PWA:** Vite PWA Plugin (@vite-pwa/sveltekit)

### Backend & Data
- **Database:** PostgreSQL (Neon or Supabase for hosted option)
- **ORM:** Drizzle ORM
- **Authentication:** Lucia Auth (SvelteKit-native)
- **API:** SvelteKit server endpoints
- **File Storage:** Cloudflare R2 or Supabase Storage (for images/PDFs)

### Hosting & Deployment
- **Hosting:** Vercel (recommended) or Cloudflare Pages
- **Database:** Neon (serverless PostgreSQL)
- **CDN:** Built into Vercel/Cloudflare

### Development Tools
- **Version Control:** Git
- **Package Manager:** pnpm (faster than npm)
- **Linting:** ESLint + Prettier
- **Type Checking:** TypeScript strict mode

## Project Structure

```
mission-prep-pwa/
├── src/
│   ├── lib/
│   │   ├── components/
│   │   │   ├── ui/           # Reusable UI components
│   │   │   ├── layout/       # Layout components (nav, footer)
│   │   │   ├── module/       # Module-specific components
│   │   │   └── admin/        # Admin panel components
│   │   ├── server/
│   │   │   ├── db/           # Database schema & queries
│   │   │   ├── auth/         # Authentication logic
│   │   │   └── services/     # Business logic
│   │   ├── stores/           # Svelte stores for state
│   │   ├── utils/            # Helper functions
│   │   └── types/            # TypeScript types
│   ├── routes/
│   │   ├── (app)/            # Main authenticated app routes
│   │   │   ├── dashboard/
│   │   │   ├── modules/
│   │   │   └── profile/
│   │   ├── (auth)/           # Authentication routes
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── admin/            # Admin panel routes
│   │   └── api/              # API endpoints
│   ├── app.html              # HTML template
│   ├── app.css               # Global styles
│   └── service-worker.ts     # PWA service worker
├── static/
│   ├── icons/                # PWA icons
│   └── manifest.json         # PWA manifest
├── drizzle/                  # Database migrations
├── .env.example
├── package.json
├── svelte.config.js
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

## Database Schema

### Core Tables

```typescript
// users table
{
  id: uuid (primary key)
  email: string (unique)
  password_hash: string
  full_name: string
  role: enum ['participant', 'admin']
  cohort: string (nullable) // e.g., "2025-Spring"
  arrival_date: date (nullable)
  created_at: timestamp
  updated_at: timestamp
}

// modules table
{
  id: uuid (primary key)
  title: string
  slug: string (unique)
  description: text
  tier: enum ['pre-arrival', 'ministry-context', 'ongoing']
  order_index: integer
  estimated_minutes: integer
  content: jsonb // Flexible content blocks
  is_published: boolean
  prerequisites: uuid[] // Array of module IDs
  created_at: timestamp
  updated_at: timestamp
}

// user_progress table
{
  id: uuid (primary key)
  user_id: uuid (foreign key to users)
  module_id: uuid (foreign key to modules)
  status: enum ['not-started', 'in-progress', 'completed']
  started_at: timestamp (nullable)
  completed_at: timestamp (nullable)
  last_position: jsonb (nullable) // Save scroll position, video timestamp, etc.
  reflection_answers: jsonb (nullable)
}

// sessions table (for Lucia Auth)
{
  id: string (primary key)
  user_id: uuid (foreign key to users)
  expires_at: timestamp
}

// content_blocks table (optional - if you want more structure)
{
  id: uuid (primary key)
  module_id: uuid (foreign key to modules)
  type: enum ['text', 'video', 'image', 'pdf', 'reflection']
  content: jsonb
  order_index: integer
}
```

## Design System

### Color Palette
```javascript
// Semantic colors for content types
const colors = {
  // Base palette
  primary: '#2563eb',      // Blue - primary actions
  secondary: '#7c3aed',    // Purple - spiritual content
  
  // Content type indicators
  logistics: '#0891b2',    // Cyan - practical/logistics
  cultural: '#059669',     // Green - cultural learning
  spiritual: '#7c3aed',    // Purple - spiritual preparation
  ministry: '#dc2626',     // Red - ministry training
  
  // Status colors
  'not-started': '#6b7280', // Gray
  'in-progress': '#f59e0b', // Amber
  'completed': '#10b981',   // Green
  
  // UI colors
  background: '#ffffff',
  surface: '#f9fafb',
  text: '#111827',
  'text-secondary': '#6b7280',
  border: '#e5e7eb',
  error: '#dc2626',
  success: '#10b981',
}
```

### Typography Scale
- **Headings:** Inter or System Font Stack
- **Body:** System Font Stack for performance
- **Japanese:** Noto Sans JP (load only when needed)

### Spacing Scale (Tailwind default)
Use consistent spacing: 4, 8, 12, 16, 24, 32, 48, 64px

### Component Patterns
- **Cards:** Rounded corners (8px), subtle shadow, hover states
- **Buttons:** Solid primary, outline secondary, ghost tertiary
- **Progress Indicators:** Linear bars and circular percentages
- **Module Cards:** Icon + title + description + progress badge

## Key Features Implementation Guide

### 1. Progressive Web App (PWA) Setup

**Requirements:**
- Installable on mobile/desktop
- Offline-capable for core content
- Background sync for progress updates
- Push notifications (future phase)

**Implementation Steps:**
1. Configure `@vite-pwa/sveltekit` plugin in `vite.config.ts`
2. Create `manifest.json` with app metadata and icons
3. Generate PWA icons (512x512, 192x192, maskable variants)
4. Implement service worker strategy:
   - Cache-first for static assets
   - Network-first for API calls with fallback
   - Background sync for progress updates when back online
5. Add "Add to Home Screen" prompt for mobile users

**Service Worker Strategy:**
```javascript
// Pseudocode strategy
Static Assets (HTML, CSS, JS, fonts): Cache-first
Module Content: Cache-first with network update
API Calls: Network-first with cache fallback
User Progress: Background sync when offline
```

### 2. Authentication System

**Flow:**
1. User registers with email/password (no email verification MVP)
2. Admin manually approves/activates accounts (or auto-activate)
3. Session-based auth with Lucia (cookies)
4. Protected routes redirect to login if not authenticated
5. Role-based access (participant vs admin)

**Security Requirements:**
- Argon2 password hashing
- CSRF protection (SvelteKit built-in)
- Secure, HttpOnly cookies
- Rate limiting on login attempts

### 3. Module System Architecture

**Content Structure (JSONB in modules.content):**
```json
{
  "blocks": [
    {
      "id": "block-1",
      "type": "text",
      "content": "<p>Rich text content with HTML</p>"
    },
    {
      "id": "block-2",
      "type": "video",
      "content": {
        "url": "https://youtube.com/embed/...",
        "provider": "youtube",
        "duration_seconds": 420
      }
    },
    {
      "id": "block-3",
      "type": "reflection",
      "content": {
        "question": "How will you apply this in your ministry context?",
        "placeholder": "Type your reflection here..."
      }
    },
    {
      "id": "block-4",
      "type": "pdf",
      "content": {
        "url": "/uploads/cultural-guide.pdf",
        "title": "Cultural Communication Guide",
        "size_mb": 2.3
      }
    }
  ]
}
```

**Module Unlocking Logic:**
- Check prerequisites are completed before showing module
- Display locked state with clear explanation
- Admin can override prerequisites per user if needed

### 4. Progress Tracking

**Auto-save Strategy:**
- Save progress every 30 seconds while user is active
- Save on navigation away from module
- Use optimistic updates (update UI immediately, sync in background)
- Show "saving..." indicator

**Completion Criteria:**
- User clicks "Mark Complete" button
- All reflection questions have responses (if required)
- Optional: Time spent threshold (e.g., must view for at least 5 minutes)

### 5. Dashboard Design

**Components:**
1. **Welcome Header** - Personalized greeting, days until arrival countdown
2. **Progress Overview** - Overall completion percentage, visual indicator
3. **Next Steps** - 2-3 recommended modules based on current progress
4. **Recent Activity** - Last 3 modules accessed with timestamps
5. **Quick Stats** - Modules completed, hours of content consumed, tier progress
6. **Upcoming Deadlines** - If certain modules have suggested completion dates

**Mobile Layout:**
- Single column stack
- Fixed bottom navigation (Dashboard, Modules, Profile)
- Collapsible sections

### 6. Admin Panel Features

**Content Management:**
- WYSIWYG editor for text blocks (TipTap or similar)
- Drag-and-drop reordering of modules and blocks
- Preview mode before publishing
- Duplicate module feature (for templating)
- Bulk operations (publish multiple, change tier)

**User Management:**
- View all participants with progress overview
- Filter by cohort, completion status
- Individual user progress detail view
- Manual progress override (mark complete, reset)
- Export progress data (CSV)

**Analytics Dashboard:**
- Completion rates by module
- Average time per module
- Drop-off points
- Cohort comparisons

### 7. Offline Functionality

**What Works Offline:**
- View all completed modules
- View in-progress modules
- Read saved reflections
- Access downloaded PDFs

**What Requires Online:**
- Video playback (YouTube embeds)
- Starting new modules
- Admin functions
- Initial login

**Sync Strategy:**
- Queue progress updates when offline
- Sync on reconnection
- Show sync status in UI
- Conflict resolution: Server wins (simpler for MVP)

## UI/UX Guidelines

### Navigation Patterns

**Authenticated User Navigation:**
```
Main Nav (persistent):
├── Dashboard (home icon)
├── Modules (book icon)
│   ├── Pre-Arrival Essentials
│   ├── Ministry Context
│   └── Ongoing Development
└── Profile (user icon)
    ├── Personal Info
    ├── Settings
    └── Logout
```

**Admin Navigation (additional):**
```
Admin Section:
├── Content Management
│   ├── All Modules
│   └── Create New
├── User Management
│   └── All Participants
└── Analytics
```

### Module Learning Flow

**Page Sequence:**
1. **Module List View** - Grid of cards, filterable by tier and status
2. **Module Detail View** - Full content with blocks, progress sidebar
3. **Completion Confirmation** - Celebrate completion, suggest next module

**Within Module:**
- Sticky progress indicator (top or side)
- Breadcrumb navigation
- "Mark Complete" button (enabled when criteria met)
- "Save & Exit" button (always available)

### Accessibility Requirements

**Must Have:**
- Keyboard navigation for all interactive elements
- Focus indicators clearly visible
- ARIA labels for screen readers
- Sufficient color contrast (4.5:1 for text)
- Responsive text sizing (respects user preferences)
- Skip to main content link
- Alt text for all images

**Nice to Have:**
- Reduced motion mode (respect prefers-reduced-motion)
- Dark mode option
- Font size controls
- High contrast mode

## Performance Targets

- **Initial Load:** <3 seconds on 3G
- **Time to Interactive:** <5 seconds on 3G
- **Lighthouse Score:** >90 across all categories
- **Core Web Vitals:**
  - LCP: <2.5s
  - FID: <100ms
  - CLS: <0.1

**Optimization Strategies:**
- Code splitting by route
- Lazy load images with loading="lazy"
- Preload critical resources
- Minimize bundle size (<200KB JS initial)
- Use SvelteKit's automatic code splitting

## Development Phases

### Phase 1: Foundation (Week 1-2)
**Goal:** Working authentication and basic module viewing

**Tasks:**
1. Initialize SvelteKit project with TypeScript
2. Set up Tailwind CSS and design tokens
3. Configure database (Drizzle + Neon)
4. Implement Lucia auth (register, login, logout)
5. Create basic layout components (header, nav, footer)
6. Build protected route structure
7. Seed database with 2-3 sample modules

**Deliverable:** User can register, login, and view hardcoded modules

### Phase 2: Core Features (Week 3-4)
**Goal:** Full module system with progress tracking

**Tasks:**
1. Build module list view with filtering
2. Implement module detail view with content blocks
3. Create progress tracking system (mark complete, auto-save)
4. Build user dashboard with stats
5. Implement prerequisite checking logic
6. Add reflection prompts and saving
7. Mobile responsive refinement

**Deliverable:** Complete learner experience functional

### Phase 3: Admin & Content (Week 5-6)
**Goal:** Staff can manage content without developer

**Tasks:**
1. Build admin authentication and role checks
2. Create module CRUD interface
3. Implement content block editor
4. Add user management views
5. Build basic analytics dashboard
6. File upload for PDFs/images
7. Module preview functionality

**Deliverable:** Admin panel fully functional

### Phase 4: PWA & Polish (Week 7-8)
**Goal:** Production-ready with offline support

**Tasks:**
1. Configure PWA manifest and service worker
2. Implement offline caching strategy
3. Add install prompts
4. Background sync for progress
5. Loading states and error handling
6. Accessibility audit and fixes
7. Performance optimization
8. User testing with 3-5 participants

**Deliverable:** Production-ready PWA

### Phase 5: Deploy & Monitor (Week 9)
**Goal:** Live with real users

**Tasks:**
1. Set up production environment (Vercel + Neon)
2. Configure domain and SSL
3. Set up error monitoring (Sentry)
4. Create backup strategy
5. Deploy to production
6. Onboard first cohort
7. Monitor usage and bugs

**Deliverable:** Live app with monitoring

## Environment Setup

### Required Environment Variables

```bash
# .env.example
# Database
DATABASE_URL="postgresql://user:password@host:5432/database"

# Authentication
AUTH_SECRET="generate-random-secret-here"

# Storage (if using Cloudflare R2 or S3)
S3_ENDPOINT="https://..."
S3_ACCESS_KEY_ID="..."
S3_SECRET_ACCESS_KEY="..."
S3_BUCKET_NAME="mission-prep-uploads"

# App Config
PUBLIC_APP_URL="http://localhost:5173"
PUBLIC_APP_NAME="Mission Prep"

# Admin (optional - for seeding first admin)
ADMIN_EMAIL="admin@example.com"
ADMIN_PASSWORD="temporary-password"
```

### Initial Setup Commands

```bash
# Install dependencies
pnpm install

# Generate Drizzle schema types
pnpm drizzle-kit generate

# Run database migrations
pnpm drizzle-kit push

# Seed database with sample data (create this script)
pnpm run seed

# Start development server
pnpm dev
```

## Testing Strategy

### Manual Testing Checklist (MVP)
- [ ] User can register and login
- [ ] Dashboard loads with correct data
- [ ] Modules display correctly
- [ ] Progress saves and persists
- [ ] Completion works and unlocks next modules
- [ ] Admin can create/edit modules
- [ ] Offline mode caches content
- [ ] Mobile responsive on iOS and Android
- [ ] Works on Chrome, Safari, Firefox

### Future: Automated Testing
- Unit tests: Vitest for utility functions
- Component tests: Testing Library
- E2E tests: Playwright for critical paths

## Common Pitfalls to Avoid

1. **Over-engineering content structure** - Start simple, iterate based on real needs
2. **Ignoring mobile-first** - Most users will be on phones
3. **Too much data in initial load** - Lazy load modules, paginate lists
4. **No loading states** - Always show feedback during async operations
5. **Forgetting error states** - Network fails, handle gracefully
6. **Not testing offline** - PWA offline mode must actually work
7. **Complex admin UI** - Staff aren't developers, keep it simple
8. **No database indexes** - Add indexes on foreign keys and query fields
9. **Storing large files in DB** - Use object storage (R2/S3) for files
10. **Not considering time zones** - Store UTC, display in user's local time

## Deployment Checklist

### Pre-Deployment
- [ ] All environment variables configured in Vercel
- [ ] Database migrations run on production DB
- [ ] SSL certificate configured
- [ ] Custom domain connected
- [ ] Error monitoring connected (Sentry)
- [ ] Database backups scheduled (Neon automatic)
- [ ] Test on real mobile devices (iOS Safari, Chrome Android)

### Post-Deployment
- [ ] Smoke test all critical paths
- [ ] Verify PWA installability
- [ ] Check analytics tracking works
- [ ] Monitor error rates first 48 hours
- [ ] Get feedback from 2-3 test users
- [ ] Document any production-specific quirks

## Success Metrics to Track

### Week 1 Metrics
- Registration completion rate
- Login success rate  
- Time to complete first module
- Mobile vs desktop usage split

### Month 1 Metrics
- Overall module completion rate
- Average modules per user
- Drop-off points (which modules lose users)
- Admin time spent on content management
- PWA install rate

### Quarter 1 Metrics
- Full program completion rate
- Staff prep time reduction (survey)
- Participant confidence ratings
- Return visit frequency (ongoing development tier)

## Support & Maintenance Plan

### User Support
- In-app help/FAQ section
- Contact form for technical issues
- Optional: WhatsApp/email support channel

### Content Updates
- Monthly content review cadence
- Update modules based on participant feedback
- Seasonal updates (new cohort prep)

### Technical Maintenance
- Monthly dependency updates
- Quarterly security audits
- Monitor and optimize slow queries
- Review and archive old user data (GDPR consideration)

## Future Enhancement Ideas (Post-MVP)

**Phase 2 Features:**
- Email notifications for deadlines and new content
- In-app messaging between participants and staff
- Team discussion forums per module
- Video call integration for live Q&A sessions
- Mobile app (React Native wrapper for PWA)

**Phase 3 Features:**
- AI-powered content recommendations
- Gamification (badges, points, leaderboards)
- Multi-language support (Japanese, Korean, Chinese)
- Integration with existing CRM/database
- Advanced analytics and reporting
- Certification/completion certificates
- Parent/supporter portal (for younger participants)

## Questions for Human Guidance

As we build this together, I'll need your input on:

1. **Branding & Design** - Do you have existing brand colors, logo, or design preferences?
2. **Content Prioritization** - Which 5-7 modules should we seed the database with for testing?
3. **Admin Access** - How many staff need admin access? Different permission levels?
4. **User Onboarding** - Self-registration or admin-invited only?
5. **Cohort Management** - How do you define cohorts? By departure date, project type, or both?
6. **Required vs Optional Modules** - Should any modules be truly mandatory before arrival?
7. **Integration Needs** - Any existing systems we need to sync with (Google Sheets, CRM, etc.)?
8. **Video Hosting** - YouTube embeds or need self-hosted video?
9. **Budget Constraints** - Hosting budget affects database and storage choices
10. **Launch Timeline** - When is the next cohort arriving? Hard deadline?

## Getting Started

### Step 1: Project Initialization
```bash
# Create new SvelteKit project
pnpm create svelte@latest mission-prep-pwa
# Choose: Skeleton project, TypeScript, ESLint, Prettier

cd mission-prep-pwa

# Install core dependencies
pnpm add -D tailwindcss postcss autoprefixer
pnpm add -D drizzle-orm drizzle-kit
pnpm add -D @vite-pwa/sveltekit
pnpm add lucia
pnpm add postgres
pnpm add zod
pnpm add lucide-svelte

# Initialize Tailwind
pnpx tailwindcss init -p
```

### Step 2: Configure Base Files
I'll guide you through setting up:
1. `svelte.config.js` - SvelteKit configuration
2. `tailwind.config.js` - Design tokens
3. `vite.config.ts` - PWA plugin setup
4. `drizzle.config.ts` - Database connection
5. Basic folder structure

### Step 3: Database Schema
We'll create the schema in `src/lib/server/db/schema.ts` and run initial migration.

### Step 4: Authentication
Set up Lucia auth with email/password.

### Step 5: First Route
Create the dashboard route and test data flow.

---

## Working with Claude Code

### How to Use This Document

**For Starting Development:**
1. Share this entire document with Claude Code
2. Tell Claude Code which phase you want to start with
3. Ask specific questions like: "Set up the project structure for Phase 1"

**For Ongoing Development:**
1. Reference specific sections: "Implement the Module System Architecture from the guide"
2. Ask for clarification: "Explain the service worker strategy in more detail"
3. Request code generation: "Create the database schema TypeScript file based on the schema section"

**For Problem-Solving:**
1. "I'm getting this error [paste error], check the relevant section in Claude.md"
2. "How should I structure the module detail component according to our UI guidelines?"

### Communication Tips

**Be Specific:**
- Good: "Create the user dashboard component with the 5 elements listed in Dashboard Design section"
- Bad: "Make a dashboard"

**Reference Sections:**
- "Following the Database Schema section, generate the Drizzle ORM schema file"
- "Implement the authentication flow described in Authentication System"

**Ask for Explanations:**
- "Why did you choose this approach for offline sync?"
- "Explain how the prerequisite checking logic works"

**Iterate:**
- "The module card looks good, but can you adjust spacing to match our Design System?"
- "Add error handling to this function per our Common Pitfalls section"

### What Claude Code Can Help With

✅ **Great for:**
- Generating boilerplate code
- Implementing specific features
- Debugging errors
- Suggesting architectural improvements
- Writing database queries
- Creating component structures
- Configuring tools and dependencies

⚠️ **Needs Human Judgment:**
- Content strategy and prioritization
- Final design decisions
- User research insights
- Business logic specifics
- Security considerations
- Deployment credentials

---

## Document Maintenance

**Last Updated:** January 18 2026
**Version:** 1.0 MVP Specification

**Update This Document When:**
- Tech stack changes
- New features are scoped
- User feedback changes requirements
- Security or performance issues discovered
- Deployment strategy changes

**Document Owner:** Japan Campus Crusade for Christ Digital Strategies Team
**Review Cadence:** Monthly during active development, quarterly in maintenance

---
