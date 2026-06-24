# Skill: db-migration

Safely create and run Prisma database migrations for Storyi.

## Usage
```
/db-migration <description>
```

Examples:
- `/db-migration add scheduled_at to posts`
- `/db-migration create media_assets table`
- `/db-migration add instagram account refresh token`

## What This Skill Does

Guides Claude through writing, validating, and running a Prisma migration end-to-end.

## Steps

1. **Read current schema** — read `prisma/schema.prisma` in full before making any changes
2. **Plan the change** — describe what fields/models are being added, modified, or removed
3. **Check for destructive changes** — if dropping a column or table, warn the user and ask for explicit confirmation before proceeding
4. **Update schema** — edit `prisma/schema.prisma` with the new changes
5. **Run migration**:
   ```bash
   npx prisma migrate dev --name <kebab-case-description>
   ```
6. **Regenerate client**:
   ```bash
   npx prisma generate
   ```
7. **Update TypeScript types** — update any types in `types/` that map to changed models
8. **Update Prisma queries** — check `lib/` and `app/api/` for queries that touch modified models and update them
9. **Type-check**:
   ```bash
   npm run typecheck
   ```

## Safety Rules
- NEVER run `prisma migrate reset` without explicit user confirmation — it wipes all data
- NEVER use `prisma db push` in production — always use `migrate dev` for tracked migrations
- For column renames: add the new column first, migrate data, then drop the old column in a separate migration
- Always check `prisma/migrations/` to understand migration history before adding new ones

## Common Patterns

### Add a nullable field (safe, no data loss)
```prisma
scheduledAt DateTime?
```

### Add a required field with default (safe)
```prisma
status PostStatus @default(DRAFT)
```

### Add a required field without default (DANGEROUS — will fail on existing rows)
- Add as nullable first, backfill data, then add NOT NULL constraint in follow-up migration
