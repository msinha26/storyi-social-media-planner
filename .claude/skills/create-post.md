# Skill: create-post

Scaffold everything needed to add a new Instagram post type or extend the post editor.

## Usage
```
/create-post <post-type>
```

Examples:
- `/create-post reel`
- `/create-post story`
- `/create-post carousel`

## What This Skill Does

Given a post type, this skill generates the full vertical slice:

1. **Prisma schema update** — adds any new fields needed for this post type to the `Post` model
2. **Migration** — runs `npx prisma migrate dev --name add-<post-type>-fields`
3. **TypeScript types** — adds the post type to `types/post.ts`
4. **API route** — creates or updates `app/api/posts/[type]/route.ts`
5. **Instagram helper** — adds publish logic in `lib/instagram.ts` for this media type
6. **UI component** — creates `components/posts/<PostType>Editor.tsx` with the editor UI
7. **Preview component** — creates `components/posts/<PostType>Preview.tsx` showing Instagram-style preview
8. **AI prompt** — adds a caption prompt template in `lib/prompts/<post-type>.ts`

## Steps

1. Ask the user for the post type if not provided
2. Check `prisma/schema.prisma` for existing Post model fields — don't duplicate
3. Add new fields to schema and run migration
4. Run `npx prisma generate`
5. Create/update type definitions in `types/post.ts`
6. Scaffold the editor component with image upload, caption field, and schedule picker
7. Scaffold the preview component styled to match Instagram's actual UI proportions
8. Wire the new type into `app/(dashboard)/posts/new/page.tsx` post type selector
9. Confirm all files type-check: `npm run typecheck`

## Notes
- Story aspect ratio: 9:16 (1080×1920px)
- Reel aspect ratio: 9:16, max 90 seconds
- Carousel: 2–10 images, all same aspect ratio
- Feed image: square (1:1), portrait (4:5), or landscape (1.91:1)
- Always import the Anthropic client from `lib/anthropic.ts` for caption generation
