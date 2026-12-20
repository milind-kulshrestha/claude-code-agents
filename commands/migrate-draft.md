---
description: Draft database migration with rollback plan
allowed-tools: Read, Glob, Grep, Bash(ls *)
argument-hint: <migration-description>
---

Draft a database migration for: $ARGUMENTS

## Step 1: Understand existing patterns
Before writing the migration, find and read existing migrations:
!`find . -path "*/migrations/*" -name "*.sql" -o -path "*/migrations/*" -name "*.ts" -o -path "*/migrations/*" -name "*.js" | head -5`

From those files, identify:
- Migration framework (knex, prisma, typeorm, sequelize, alembic, etc.)
- Naming convention (timestamps, sequential numbers)
- File structure and boilerplate

## Step 2: Check current schema
Read the affected tables/models to understand current state.

## Step 3: Identify constraints
- Foreign key constraints that reference or are referenced by affected tables
- Indexes on affected columns
- Triggers or views that depend on the schema

## Step 4: Generate migration

**UP migration (the change):**
- Write the forward migration
- Use transactions where supported
- Add indexes CONCURRENTLY if PostgreSQL and table is large

**DOWN migration (exact rollback):**
- Write the exact reverse operation
- Ensure rollback restores previous state completely

**Data migration (if needed):**
- Script to transform existing data
- Handle NULL values and edge cases

## Step 5: Safety checklist
- [ ] Migration is idempotent (safe to run twice)
- [ ] Rollback restores exact previous state
- [ ] No data loss in either direction
- [ ] Backward compatible with current application code
- [ ] Index additions use CONCURRENTLY (if PostgreSQL on large tables)
- [ ] Estimated execution time for production (based on table size)

## Output
Provide the complete migration files ready to save.
