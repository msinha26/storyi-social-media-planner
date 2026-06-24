# Skill: feature-scaffold

Scaffold a complete new feature end-to-end for Storyi.

## Usage
```
/feature-scaffold <feature-name>
```

Examples:
- `/feature-scaffold hashtag-sets`
- `/feature-scaffold post-analytics`
- `/feature-scaffold draft-folder`

## What This Skill Does

Creates the full vertical slice for a new feature: page, API, database, types, and components.

## Steps

1. **Clarify scope** — ask the user for a one-sentence description of the feature if not obvious
2. **Design the data model** — identify what new Prisma models or fields are needed
3. **Run db-migration skill** if schema changes are required
4. **Create TypeScript types** in `types/<feature-name>.ts`
5. **Create API route** at `app/api/<feature-name>/route.ts` with GET and POST handlers
6. **Create server action** at `app/(dashboard)/<feature-name>/actions.ts` for form mutations
7. **Create page** at `app/(dashboard)/<feature-name>/page.tsx` as a server component
8. **Create UI components** in `components/<feature-name>/`:
   - `<FeatureName>List.tsx` — lists existing items
   - `<FeatureName>Form.tsx` — create/edit form (client component)
9. **Wire into sidebar nav** — add the new route to `components/layout/Sidebar.tsx`
10. **Type-check**: `npm run typecheck`
11. **Lint**: `npm run lint`

## Architecture Reminders
- Pages are server components — fetch data directly with Prisma in the page file
- Forms are client components — use server actions for mutations, not fetch calls
- All Anthropic/AI calls must go through `lib/anthropic.ts`
- All Instagram API calls must go through `lib/instagram.ts`
- Protected routes live under `app/(dashboard)/` — middleware handles auth automatically

## Output Checklist
After scaffolding, confirm:
- [ ] Schema updated and migration ran
- [ ] Prisma client regenerated
- [ ] API route responds to GET and POST
- [ ] Page renders without errors at the new route
- [ ] Sidebar link added
- [ ] No TypeScript errors
- [ ] No lint errors
