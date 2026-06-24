# Storyi — Social Media Planner

## Project Overview
Storyi is an Instagram-only social media content planner. It helps creators and brands plan, schedule, preview, and publish Instagram posts from a single dashboard. AI-powered caption generation is provided via the Anthropic Claude API.

## Tech Stack
- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Auth + Database**: Supabase (auth, storage, Postgres)
- **ORM**: Prisma
- **AI**: Anthropic Claude API (caption generation, content ideas)
- **Deployment**: Vercel

## Folder Structure
```
storyi-social-media-planner/
├── app/                    # Next.js App Router pages and layouts
│   ├── (auth)/             # Login, signup, password reset
│   ├── (dashboard)/        # Protected app routes
│   │   ├── calendar/       # Content calendar view
│   │   ├── posts/          # Post list and editor
│   │   └── settings/       # Account and Instagram connection settings
│   ├── api/                # API routes (Next.js route handlers)
│   │   ├── posts/
│   │   ├── schedule/
│   │   └── ai/
│   └── layout.tsx
├── components/             # Reusable React components
│   ├── ui/                 # Base UI primitives (buttons, inputs, modals)
│   ├── calendar/           # Calendar grid and day/week views
│   ├── posts/              # Post card, post editor, Instagram preview
│   └── layout/             # Sidebar, header, nav
├── lib/                    # Shared utilities and clients
│   ├── supabase/           # Supabase client (server + browser)
│   ├── anthropic.ts        # Anthropic Claude client
│   ├── instagram.ts        # Instagram Graph API helpers
│   └── utils.ts
├── hooks/                  # Custom React hooks
├── prisma/
│   ├── schema.prisma       # Database schema
│   └── migrations/
├── types/                  # Global TypeScript types
└── public/
```

## Key Features
- **Content Calendar**: Monthly/weekly grid showing scheduled Instagram posts
- **Post Editor**: Rich editor with image upload, caption writing, hashtag suggestions
- **Instagram Preview**: Real-time preview of how the post will look on Instagram (feed, reel, story)
- **AI Caption Generator**: Uses Claude to generate captions and hashtag sets based on image and tone
- **Scheduling**: Schedule posts for future publishing via Instagram Graph API
- **Analytics**: Basic engagement metrics pulled from Instagram Graph API

## Dev Commands
```bash
npm run dev          # Start development server (localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm run typecheck    # TypeScript type check (tsc --noEmit)
npx prisma studio    # Open Prisma DB GUI
npx prisma migrate dev --name <name>   # Create and run a new migration
npx prisma generate  # Regenerate Prisma client after schema changes
```

## Environment Variables
Create a `.env.local` file at the repo root. Required variables:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Anthropic (Claude)
ANTHROPIC_API_KEY=

# Instagram Graph API
INSTAGRAM_APP_ID=
INSTAGRAM_APP_SECRET=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Database Schema (Prisma)
Key models:
- `User` — linked to Supabase auth, owns workspaces
- `InstagramAccount` — connected Instagram Business account (access token, username, page ID)
- `Post` — a single Instagram post (caption, media URLs, status, scheduled_at)
- `MediaAsset` — uploaded images/videos stored in Supabase Storage
- `Schedule` — recurring schedule rules (e.g. every Tuesday at 9am)

## Code Conventions
- Use **server components** by default; add `"use client"` only when needed (event handlers, hooks)
- **Server actions** for form mutations; API routes only for webhook endpoints or third-party callbacks
- All database access goes through `lib/prisma.ts` singleton
- All Anthropic calls go through `lib/anthropic.ts` — never call the SDK directly in components
- Tailwind only — no inline styles, no CSS modules
- Component files: PascalCase (`PostCard.tsx`); utility files: camelCase (`formatDate.ts`)
- Co-locate component-specific types in the component file; shared types go in `types/`

## Instagram Graph API Notes
- Requires a **Facebook Page** connected to an **Instagram Business or Creator account**
- Publishing flow: upload media container → publish container → verify status
- Rate limits: 200 API calls per user per hour
- Supported post types: feed image, carousel, reel, story (story via `STORIES` media type)
- Webhook for post status updates must be registered in Facebook Developer Console

## AI (Claude) Usage
- Model: `claude-sonnet-4-6` for caption generation (balance of speed and quality)
- Prompt includes: image description (user-provided or auto-extracted), tone preference, target audience, character limit
- Always stream responses for caption generation so the UI feels responsive
- Keep system prompts in `lib/prompts/` as constants — never hardcode in components

## Testing
- **Unit/integration**: Vitest + React Testing Library
- **E2E**: Playwright (future)
- Run tests: `npm test`
- Test files: co-located as `ComponentName.test.tsx` or in `__tests__/` for lib utilities

## Deployment (Vercel)
- Push to `main` triggers production deploy
- Push to any other branch creates a preview deployment
- All env vars must be set in Vercel dashboard under Project Settings → Environment Variables
- Supabase connection pooling: use `?pgbouncer=true` connection string for serverless functions
