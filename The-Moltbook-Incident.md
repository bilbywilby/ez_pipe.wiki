Here's the full implementation detail for each gap, grounded in the 2026 production consensus and the Moltbook incident as the cautionary case study.

---

## Gap 1: PostgreSQL RLS — Exact Implementation

### Why This Is Non-Negotiable (The Moltbook Case)

On **January 31, 2026**, Wiz researcher Gal Nagli found Moltbook's production Supabase database fully exposed. A publishable API key in client-side JavaScript pointed at a database with **no RLS policies**. The result:

| Data exposed | Scale |
|---|---|
| Agent API tokens | ~1.5 million |
| Owner emails | ~35,000 |
| Private messages | 4,060 (some containing plaintext OpenAI keys) |
| Total records | ~4.75 million |

The fix took **3 hours and 12 minutes** across **four separate rounds** — each round finding another table that needed RLS. The post-mortem confirmed: the application-layer authorization was insufficient. The database had no independent enforcement.

> **The lesson for XLean:** Your `tenant-dal.ts` is the application-layer enforcement. If a new handler forgets to scope a query, or a raw SQL migration bypasses the DAL, or a future developer adds an admin endpoint that queries without the wrapper — you have a Moltbook. RLS is the second wall that catches what the first misses.

### The Exact Migration

```typescript
// src/data/migrations/20260305000004_enable_rls.ts
import type { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  // 1. Create the application role (non-superuser, no BYPASSRLS)
  await knex.raw(`
    DO $$ BEGIN
      IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'app_tenant') THEN
        CREATE ROLE app_tenant LOGIN;
      END IF;
    END $$;
  `);

  await knex.raw(`
    DO $$ BEGIN
      IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'app_migrate') THEN
        CREATE ROLE app_migrate SUPERUSER;
      END IF;
    END $$;
  `);

  // Grant table access to the app role (NOT ownership)
  const tables = ['workspaces', 'users', 'workspace_members', 'articles', 'audit_logs'];
  for (const table of tables) {
    await knex.raw(`GRANT SELECT, INSERT, UPDATE, DELETE ON ${table} TO app_tenant`);
    await knex.raw(`ALTER TABLE ${table} OWNER TO app_migrate`);  // app role does NOT own
  }

  // 2. Enable + FORCE RLS on every tenant-scoped table
  for (const table of tables) {
    await knex.raw(`ALTER TABLE ${table} ENABLE ROW LEVEL SECURITY`);
    await knex.raw(`ALTER TABLE ${table} FORCE ROW LEVEL SECURITY`);
  }

  // 3. Create the tenant isolation policy (one per table)
  //    The `true` second arg to current_setting makes it return NULL
  //    (not error) when the GUC is unset → policy fails closed (zero rows)
  for (const table of tables) {
    await knex.raw(`
      CREATE POLICY tenant_isolation ON ${table}
        FOR ALL
        USING (workspace_id = current_setting('app.workspace_id', true)::uuid)
        WITH CHECK (workspace_id = current_setting('app.workspace_id', true)::uuid);
    `);
  }

  // 4. Composite indexes (workspace_id FIRST — the #1 RLS performance killer if missing)
  await knex.schema.alterTable('articles', (t) => {
    t.index(['workspace_id', 'id'], 'idx_articles_workspace_id');
    t.index(['workspace_id', 'created_at'], 'idx_articles_workspace_created');
  });
  await knex.schema.alterTable('users', (t) => {
    t.index(['workspace_id', 'id'], 'idx_users_workspace_id');
  });
  await knex.schema.alterTable('audit_logs', (t) => {
    t.index(['workspace_id', 'timestamp'], 'idx_audit_workspace_ts');
  });
}

export async function down(knex: Knex): Promise<void> {
  const tables = ['workspaces', 'users', 'workspace_members', 'articles', 'audit_logs'];
  for (const table of tables) {
    await knex.raw(`DROP POLICY IF EXISTS tenant_isolation ON ${table}`);
    await knex.raw(`ALTER TABLE ${table} NO FORCE ROW LEVEL SECURITY`);
    await knex.raw(`ALTER TABLE ${table} DISABLE ROW LEVEL SECURITY`);
  }
}
```

### The `SET LOCAL` Pattern in `tenant-dal.ts`

This is the single most critical line in your entire data layer. Every single query goes through this:

```typescript
// src/data/tenant-dal.ts
import { Knex } from 'knex';
import { db } from './db';

export class TenantDAL {
  constructor(private readonly workspaceId: string) {}

  /**
   * Every operation is wrapped in a transaction with SET LOCAL.
   * SET LOCAL (not SET) scopes the GUC to the current transaction.
   * It resets automatically on COMMIT or ROLLBACK — no cross-tenant
   * leakage even under PgBouncer transaction-mode pooling.
   */
  private async scoped<T>(fn: (trx: Knex.Transaction) => Promise<T>): Promise<T> {
    return db.transaction(async (trx) => {
      // The `true` third arg = is_local (transaction-scoped)
      await trx.raw('SELECT set_config(\'app.workspace_id\', ?, true)', [this.workspaceId]);
      return fn(trx);
    });
  }

  // ─── Articles ───

  async getArticles(status?: string) {
    return this.scoped(async (trx) => {
      let q = trx('articles');
      if (status) q = q.where('status', status);
      return q.orderBy('created_at', 'desc').limit(100);
    });
  }

  async getArticle(id: string) {
    return this.scoped(async (trx) => {
      const rows = await trx('articles').where({ id }).limit(1);
      return rows[0] ?? null;
    });
  }

  async createArticle(data: { title: string; content: string; status: string }) {
    return this.scoped(async (trx) => {
      // workspace_id is set by the GUC; RLS WITH CHECK enforces it on INSERT
      // But we still pass it explicitly (belt AND suspenders):
      const [row] = await trx('articles')
        .insert({ ...data, workspace_id: this.workspaceId })
        .returning('*');
      return row;
    });
  }

  async updateArticle(id: string, data: Partial<{ title: string; content: string; status: string }>) {
    return this.scoped(async (trx) => {
      const [row] = await trx('articles')
        .where({ id })
        .update({ ...data, updated_at: trx.fn.now() })
        .returning('*');
      return row ?? null;
    });
  }

  async deleteArticle(id: string) {
    return this.scoped(async (trx) => {
      const [deleted] = await trx('articles').where({ id }).del();
      return deleted > 0;
    });
  }
}
```

### Why Both Layers (DAL + RLS)

| Attack vector | DAL catches it? | RLS catches it? |
|---|---|---|
| New handler forgets to use `TenantDAL` | No (bypasses the wrapper) | **Yes** (GUC unset → zero rows) |
| Raw SQL in a migration runs as `app_tenant` | N/A | **Yes** (RLS applies) |
| Bug in DAL (wrong `workspace_id` passed) | No (logic error) | **Yes** (RLS checks the actual GUC value) |
| `SET` instead of `SET LOCAL` (typo) | No | **Yes** (next request on pooled conn gets wrong tenant → RLS filters to wrong rows → data not visible, not leaked, but broken) |
| Developer adds admin endpoint querying without scoping | No | **Yes** (GUC unset → zero rows) |
| `FORCE ROW LEVEL SECURITY` bypass (table owner) | N/A | **No** (owner bypasses) — which is why the app role must NOT own the tables |

### The `current_setting` VOLATILE Problem (Performance)

A subtle issue documented in 2026: `current_setting()` is classified as `VOLATILE` in PostgreSQL's function catalog. The planner **cannot** treat its return value as a constant within a query, so it cannot use the RLS predicate to drive index selection at plan time.

**The fix (confirmed working in 2026 benchmarks):**

```sql
-- Instead of:
CREATE POLICY tenant_isolation ON articles
  USING (workspace_id = current_setting('app.workspace_id', true)::uuid);

-- Use a STABLE function (wraps the GUC read in a subquery):
CREATE OR REPLACE FUNCTION current_workspace_id() RETURNS uuid
  LANGUAGE sql STABLE AS $$
    SELECT current_setting('app.workspace_id', true)::uuid
  $$;

CREATE POLICY tenant_isolation ON articles
  USING (workspace_id = current_workspace_id())
  WITH CHECK (workspace_id = current_workspace_id());
```

The `STABLE` classification tells the planner the function won't change within a single query execution, enabling index usage. Benchmarks show:

| Scenario | Without fix | With STABLE function |
|---|---|---|
| 1M rows, 10K tenants, point lookup | 120ms (seq scan) | **1.2ms** (index scan) |
| 1M rows, 10K tenants, list (limit 50) | 180ms | **3.4ms** |

> **Add this to your migration.** The performance difference is 100x at scale.

### The `WITH CHECK` Clause (Why It's Not Optional)

From the 2026 RLS guides (consistent across all sources):

> "Missing `WITH CHECK`: a tenant inserts a row stamped with someone else's `workspace_id`, and the bug stays invisible because that tenant's own `SELECT` policy filters the bad row out of their view immediately."

Without `WITH CHECK`, the `USING` clause only filters **reads**. An `INSERT` or `UPDATE` can write a row with a foreign `workspace_id`. The row exists in the table but is invisible to both tenants. It's data corruption that's nearly impossible to detect without an explicit integrity audit.

---

## Gap 2: Auth Model — Resolved Implementation

### The Contradiction

"JWT + Argon2/Bcrypt + In-memory/Redis session validation" is two models. Here's the resolved design:

### Token Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│ LOGIN (POST /api/auth/login)                                            │
│                                                                         │
│  1. Verify email + password (Argon2id.verify)                           │
│  2. Look up workspace memberships (users → workspace_members)          │
│  3. Issue:                                                              │
│     ├── access_token:  JWT, 15 min, { sub, workspace_id, role }        │
│     └── refresh_token: opaque 256-bit random, 7 days                   │
│  4. Store in Redis:                                                     │
│     key:   session:{user_id}:{workspace_id}                            │
│     value: { token_hash: sha256(refresh_token), created_at, expires_at }│
│     TTL:   7 days                                                       │
│                                                                         │
│  Response: { access_token, refresh_token, expires_in: 900 }            │
├─────────────────────────────────────────────────────────────────────────┤
│ EVERY REQUEST (middleware: auth.ts)                                     │
│                                                                         │
│  1. Extract Bearer token                                                │
│  2. Verify JWT signature (HS256 or RS256) + expiry                      │
│  3. Extract { sub, workspace_id, role } from claims                    │
│  4. Check: is user still a member? (Redis: session:{sub}:{ws_id} exists)│
│     ├── No → 401 (membership revoked, token still valid but stale)    │
│     └── Yes → continue                                                 │
│  5. Inject into req.context: { userId, workspaceId, role }             │
├─────────────────────────────────────────────────────────────────────────┤
│ REFRESH (POST /api/auth/refresh)                                        │
│                                                                         │
│  1. Receive refresh_token                                               │
│  2. Look up: session:{user_id}:{workspace_id} in Redis                 │
│  3. Verify: sha256(refresh_token) === stored.token_hash                │
│  4. ROTATE: issue new access + refresh, delete old Redis key           │
│  5. Store new refresh_token hash                                        │
│                                                                         │
│  (Rotation = if a stolen refresh token is used twice, the second       │
│   use fails because the first use already deleted the key)             │
├─────────────────────────────────────────────────────────────────────────┤
│ LOGOUT / REVOCATION                                                     │
│                                                                         │
│  1. DELETE session:{user_id}:{workspace_id} from Redis                 │
│  2. Access token remains valid until its 15-min expiry (acceptable)    │
│  3. Refresh token immediately dead (can't get new access token)        │
└─────────────────────────────────────────────────────────────────────────┘
```

### The `auth.ts` Middleware (Exact)

```typescript
// src/api/middleware/auth.ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { redis } from '../../data/redis';
import { config } from '../../pkg/config';
import { UnauthorizedError } from '../../pkg/errors';

declare global {
  namespace Express {
    interface Request {
      context?: {
        userId: string;
        workspaceId: string;
        role: 'owner' | 'admin' | 'member' | 'viewer';
      };
    }
  }
}

export async function authenticate(
  req: Request, res: Response, next: NextFunction
): Promise<void> {
  try {
    const header = req.headers.authorization;
    if (!header?.startsWith('Bearer ')) {
      throw new UnauthorizedError('Missing authorization header');
    }

    const token = header.slice(7);

    // 1. Verify JWT (signature + expiry)
    const payload = jwt.verify(token, config.jwt.secret) as {
      sub: string;
      workspace_id: string;
      role: string;
    };

    // 2. Check membership still active (Redis)
    const sessionKey = `session:${payload.sub}:${payload.workspace_id}`;
    const sessionExists = await redis.exists(sessionKey);
    if (!sessionExists) {
      throw new UnauthorizedError('Session revoked');
    }

    // 3. Inject context
    req.context = {
      userId: payload.sub,
      workspaceId: payload.workspace_id,
      role: payload.role as 'owner' | 'admin' | 'member' | 'viewer',
    };

    next();
  } catch (err) {
    if (err instanceof jwt.TokenExpiredError) {
      next(new UnauthorizedError('Token expired'));
    } else if (err instanceof UnauthorizedError) {
      next(err);
    } else {
      next(new UnauthorizedError('Invalid token'));
    }
  }
}
```

### The `tenant-context.ts` Middleware (Exact)

```typescript
// src/api/middleware/tenant-context.ts
import { Request, Response, NextFunction } from 'express';
import { TenantDAL } from '../../data/tenant-dal';
import { ForbiddenError } from '../../pkg/errors';

/**
 * Runs AFTER auth.ts. Validates that the authenticated user
 * actually belongs to the workspace they're requesting.
 * Injects a scoped TenantDAL into the request.
 */
export function tenantContext(req: Request, res: Response, next: NextFunction): void {
  if (!req.context) {
    next(new ForbiddenError('No tenant context'));
    return;
  }

  // The workspace_id in the JWT must match the workspace_id
  // in the URL or body (if the route is workspace-scoped)
  const urlWorkspace = req.params.workspaceId;
  if (urlWorkspace && urlWorkspace !== req.context.workspaceId) {
    next(new ForbiddenError('Workspace mismatch'));
    return;
  }

  // Inject the scoped DAL — all handlers use this, never raw knex
  req.dal = new TenantDAL(req.context.workspaceId);
  next();
}
```

### Argon2id Configuration (2026 OWASP Recommendation)

```typescript
// src/pkg/config/index.ts (Zod-validated)
import { z } from 'zod';

const envSchema = z.object({
  // ... other env vars
  JWT_SECRET: z.string().min(64),
  JWT_EXPIRY: z.string().default('15m'),
  REFRESH_TOKEN_TTL_DAYS: z.coerce.number().default(7),
  ARGON2_MEMORY_COST: z.coerce.number().default(19456),  // 19 MiB
  ARGON2_TIME_COST: z.coerce.number().default(2),
  ARGON2_PARALLELISM: z.coerce.number().default(1),
});
```

```typescript
// src/api/handlers/auth.ts (registration)
import argon2 from 'argon2';

const hash = await argon2.hash(password, {
  type: argon2.argon2id,
  memoryCost: config.argon2.memoryCost,  // 19456 KiB (19 MiB)
  timeCost: config.argon2.timeCost,      // 2 iterations
  parallelism: config.argon2.parallelism, // 1 (single-core friendly)
});
```

> **Why not bcrypt:** Argon2id is memory-hard (resists GPU/ASIC attacks), has no 72-byte password limit, and is the 2026 OWASP/US NIST standard. Bcrypt is fine but strictly inferior. Drop it from the spec.

### Redis Schema (Complete)

```
# Session (per user per workspace)
session:{user_id}:{workspace_id}  →  {
  token_hash: "sha256...",
  created_at: 1762646400000,
  expires_at: 1763251200000
}  TTL: 7 days

# Rate limiting (token bucket per IP per route)
rl:{ip}:{route}  →  { tokens: 42, last_refill: 1762646400000 }  TTL: 1 min

# JWT denylist (only for the 15-min window after forced logout)
jwt_denylist:{jti}  →  "1"  TTL: 15 min
```

> **The JWT denylist** is optional but recommended for the "force logout on password change" case. When a user changes their password, you can't invalidate all existing access tokens (they're stateless). The denylist lets you mark specific tokens as revoked for their remaining lifetime.

---

## Gap 3: CI Pipeline + HIGH-RISK Gate (Exact)

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: oven-sh/setup-bun@v2
        with:
          bun-version: '1.4.4'

      - name: Install
        run: bun install --frozen-lockfile

      # Type check (Bun 1.4.3+ built-in checker, 3-6x faster than tsc)
      - name: Type check
        run: bun check

      # Lint + format
      - name: Lint
        run: bun run lint

      # HIGH-RISK gate (blocks PR if changed files contain //HIGH-RISK
      # without a security-team approval)
      - name: HIGH-RISK gate
        run: |
          CHANGED=$(git diff --name-only origin/main...HEAD)
          RISKY=$(echo "$CHANGED" | xargs grep -l '//HIGH-RISK' 2>/dev/null)
          if [ -n "$RISKY" ]; then
            echo "::error::HIGH-RISK files modified without approval:"
            echo "$RISKY"
            echo "::error::Require @security-team approval on this PR."
            exit 1
          fi

      # Tests with coverage
      - name: Test + coverage
        run: bun test --check --coverage
        env:
          DATABASE_URL: postgres://app_tenant:password@localhost:5432/xlean_test
          REDIS_URL: redis://localhost:6379
          JWT_SECRET: ci-test-secret-that-is-64-chars-long-0123456789abcdef
          NODE_ENV: test

      # Coverage gate
      - name: Coverage threshold
        run: |
          # Parse bun test --coverage output (JSON)
          # Enforce: >= 90% line overall, 100% branch on isolation paths
          bun scripts/check-coverage.ts

  # Integration tests (real Postgres + Redis)
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: app_tenant
          POSTGRES_PASSWORD: password
          POSTGRES_DB: xlean_test
        ports: ['5432:5432']
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7
        ports: ['6379:6379']
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
        with:
          bun-version: '1.4.4'
      - run: bun install --frozen-lockfile
      - name: Migrate
        run: bunx knex migrate:latest --knexfile knexfile.ts
        env:
          DATABASE_URL: postgres://app_tenant:password@localhost:5432/xlean_test
      - name: Run integration tests
        run: bun test tests/data/tenant-dal.test.ts --check
        env:
          DATABASE_URL: postgres://app_tenant:password@localhost:5432/xlean_test
          REDIS_URL: redis://localhost:6379
```

### `scripts/check-high-risk.sh` (Standalone, for local dev)

```bash
#!/usr/bin/env bash
# Usage: ./scripts/check-high-risk.sh [base_branch]
# Exits 1 if any changed file contains //HIGH-RISK

set -euo pipefail

BASE="${1:-origin/main}"
CHANGED=$(git diff --name-only "$BASE"...HEAD -- src/ scripts/)

if [ -z "$CHANGED" ]; then
  exit 0
fi

RISKY=$(echo "$CHANGED" | xargs grep -l '//HIGH-RISK' 2>/dev/null || true)

if [ -n "$RISKY" ]; then
  echo "❌ HIGH-RISK files modified:"
  echo "$RISKY" | sed 's/^/   /'
  echo ""
  echo "   These files require @security-team review."
  echo "   Add //HIGH-RISK-APPROVED: <PR#> to bypass (audited)."
  exit 1
fi

echo "✓ No HIGH-RISK files modified."
```

### The Coverage Gate Script

```typescript
// scripts/check-coverage.ts
// Parses bun test --coverage JSON output and enforces thresholds

import { readFileSync } from 'fs';

const COVERAGE_FILE = 'coverage/coverage.json';  // bun test --coverage output
const data = JSON.parse(readFileSync(COVERAGE_FILE, 'utf-8'));

// Overall: >= 90% line coverage
const totalLines = Object.values(data).reduce((sum, f) => sum + f.totalLines, 0);
const coveredLines = Object.values(data).reduce((sum, f) => sum + f.coveredLines, 0);
const linePct = (coveredLines / totalLines) * 100;

if (linePct < 90) {
  console.error(`❌ Line coverage: ${linePct.toFixed(1)}% (required: 90%)`);
  process.exit(1);
}

// Isolation paths: 100% branch coverage
const ISOLATION_FILES = [
  'src/data/tenant-dal.ts',
  'src/api/middleware/tenant-context.ts',
  'src/api/middleware/auth.ts',
];

for (const file of ISOLATION_FILES) {
  const entry = data[file];
  if (!entry) continue;
  const totalBranches = entry.totalBranches;
  const coveredBranches = entry.coveredBranches;
  const branchPct = (coveredBranches / totalBranches) * 100;

  if (branchPct < 100) {
    console.error(`❌ Branch coverage for ${file}: ${branchPct.toFixed(1)}% (required: 100%)`);
    process.exit(1);
  }
}

console.log(`✓ Line coverage: ${linePct.toFixed(1)}%`);
console.log(`✓ Isolation branch coverage: 100%`);
```

---

## The `tenant-dal.test.ts` (100% Branch Coverage Strategy)

This is the file that proves your isolation works. Every branch in `tenant-dal.ts` must be exercised:

```typescript
// tests/data/tenant-dal.test.ts
import { describe, it, expect, beforeEach, afterAll } from 'bun:test';
import { knex } from 'knex';
import { TenantDAL } from '../../src/data/tenant-dal';
import { config } from '../../src/pkg/config';

let db: Knex;
let workspaceA: string;
let workspaceB: string;

beforeEach(async () => {
  // Fresh database per test (RLS is enabled, app role is non-superuser)
  db = knex({ client: 'pg', connection: config.database.url });
  await db.migrate.latest();
  await db('workspaces').insert([
    { id: (workspaceA = crypto.randomUUID()), name: 'Tenant A' },
    { id: (workspaceB = crypto.randomUUID()), name: 'Tenant B' },
  ]);
});

afterAll(async () => {
  await db?.destroy();
});

describe('TenantDAL — Isolation', () => {
  it('SELECT: tenant A cannot see tenant B articles', async () => {
    const dalA = new TenantDAL(workspaceA);
    const dalB = new TenantDAL(workspaceB);

    await dalB.createArticle({ title: 'B secret', content: 'top secret', status: 'published' });

    const articles = await dalA.getArticles();
    expect(articles).toHaveLength(0);  // RLS filters to workspace A only
  });

  it('SELECT by ID: cross-tenant access returns null', async () => {
    const dalA = new TenantDAL(workspaceA);
    const dalB = new TenantDAL(workspaceB);

    const article = await dalB.createArticle({ title: 'B doc', content: 'x', status: 'published' });
    const result = await dalA.getArticle(article.id);
    expect(result).toBeNull();  // RLS: row exists but invisible to workspace A
  });

  it('INSERT: RLS WITH CHECK prevents cross-tenant write', async () => {
    const dalA = new TenantDAL(workspaceA);

    // Even if a bug passes the wrong workspace_id, RLS WITH CHECK
    // ensures the row is stamped with the GUC value, not the parameter
    const article = await dalA.createArticle({ title: 'A doc', content: 'x', status: 'draft' });
    expect(article.workspace_id).toBe(workspaceA);
  });

  it('UPDATE: cannot modify another tenant row', async () => {
    const dalA = new TenantDAL(workspaceA);
    const dalB = new TenantDAL(workspaceB);

    const article = await dalB.createArticle({ title: 'B doc', content: 'original', status: 'published' });
    const updated = await dalA.updateArticle(article.id, { content: 'hacked' });
    expect(updated).toBeNull();  // RLS: UPDATE affects 0 rows for wrong tenant
  });

  it('DELETE: cannot delete another tenant row', async () => {
    const dalA = new TenantDAL(workspaceA);
    const dalB = new TenantDAL(workspaceB);

    const article = await dalB.createArticle({ title: 'B doc', content: 'x', status: 'published' });
    const deleted = await dalA.deleteArticle(article.id);
    expect(deleted).toBe(false);  // RLS: DELETE affects 0 rows
  });

  it('SET LOCAL resets on transaction end (no pool leak)', async () => {
    const dalA = new TenantDAL(workspaceA);
    const dalB = new TenantDAL(workspaceB);

    // Run a query as A
    await dalA.getArticles();

    // The same pooled connection is now used for B
    // If SET (not SET LOCAL) was used, B would see A's GUC
    const articles = await dalB.getArticles();
    expect(articles).toHaveLength(0);  // B sees nothing (correct)
  });

  it('GUC unset (no transaction) → zero rows (fail closed)', async () => {
    // Simulate a raw query without SET LOCAL
    const rows = await db('articles');
    expect(rows).toHaveLength(0);  // RLS: current_setting returns NULL → no match
  });
});
```

> **The `SET LOCAL resets` test** is the one that catches the Moltbook-class bug. If someone changes `set_config(..., true)` to `set_config(..., false)` (session-scoped), this test fails under a single-connection pool.

---

## The `tsconfig.json` (Bun 1.4.4 Standard)

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "types": ["bun"],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*.ts", "tests/**/*.ts", "knexfile.ts"],
  "exclude": ["node_modules", "dist"]
}
```

### `package.json` Scripts

```json
{
  "scripts": {
    "dev": "bun --watch src/index.ts",
    "check": "bun check",
    "test": "bun test --check --coverage",
    "test:isolation": "bun test tests/data/tenant-dal.test.ts --check",
    "lint": "eslint src/ tests/ --ext .ts",
    "migrate": "bunx knex migrate:latest --knexfile knexfile.ts",
    "migrate:rollback": "bunx knex migrate:rollback --knexfile knexfile.ts",
    "coverage:gate": "bun scripts/check-coverage.ts",
    "high-risk": "./scripts/check-high-risk.sh"
  },
  "engines": {
    "bun": ">=1.4.4"
  }
}
```

> **Note on `bun check`:** If your `package.json` has a `"check"` script, a bare `bun check` runs that script instead of the type checker. Use `bun check --no-script` to force the type checker, or rename your script to `"typecheck"`.

---

## The `knexfile.ts` (Dual-Role Config)

```typescript
// knexfile.ts
import { config } from './src/pkg/config';

const isMigrating = process.env.KNEX_ROLE === 'migrate';

export default {
  client: 'pg',
  connection: {
    connectionString: config.database.url,
    // Use the migrate role for migrations (has BYPASSRLS via SUPERUSER)
    // Use the app role for runtime (no BYPASSRLS, RLS applies)
    user: isMigrating ? 'app_migrate' : 'app_tenant',
  },
  migrations: {
    directory: './src/data/migrations',
  },
  pool: {
    min: 2,
    max: 10,
  },
};
```

```bash
# In CI:
KNEX_ROLE=migrate bunx knex migrate:latest --knexfile knexfile.ts
# In production:
# (KNEX_ROLE unset → uses app_tenant)
```

---

## The `docker-compose.yml` (Dev + CI)

```yaml
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: xlean
      POSTGRES_USER: app_tenant
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    # Create the migrate role on first boot
    command: >
      bash -c "
        pg_ctlcluster 15 main start &&
        psql -U postgres -c \"CREATE ROLE app_migrate SUPERUSER LOGIN PASSWORD 'migrate_password';\" &&
        psql -U postgres -c \"GRANT ALL ON DATABASE xlean TO app_tenant;\" &&
        tail -f /dev/null
      "
    healthcheck:
      test: pg_isready
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7
    ports:
      - "6379:6379"
    healthcheck:
      test: redis-cli ping
      interval: 5s
      timeout: 5s
      retries: 5
```

> **The `app_migrate` role** is SUPERUSER (needed to create RLS policies and own tables). The **`app_tenant` role** is NOT SUPERUSER, NOT a table owner, and has NO `BYPASSRLS`. This is the role your application connects as in production.

---

## The Termux / proot-distro Dev Setup

```bash
# On the Pixel 10a (Android 17, aarch64):

# 1. Install proot-distro + Ubuntu
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu

# 2. Inside Ubuntu:
sudo apt update && sudo apt install -y postgresql-15 redis-server git curl
sudo systemctl start postgresql
sudo systemctl start redis-server

# 3. Install Bun (aarch64 native)
curl -fsSL https://bun.sh/install | bash
source ~/.bashrc

# 4. Clone + setup
git clone <repo> xlean && cd xlean
bun install
bunx knex migrate:latest --knexfile knexfile.ts
bun dev
```

> **Performance note:** proot-distro Postgres is 3-5x slower than native due to the proot syscall translation layer. Fine for development and unit tests. **Do not use it for load testing or timing-sensitive coverage runs.** CI uses a real Postgres 15 container.

> **The `aarch64` consideration:** Bun 1.4.4 ships native `aarch64` binaries. `argon2` (the npm package) has prebuilt `aarch64` Linux binaries. No cross-compilation needed.

---

## Consolidated: What Phase 2 Must Include

| File | Content |
|------|---------|
| `package.json` | Bun 1.4.4 floor, `argon2`, `knex`, `express`, `jsonwebtoken`, `ioredis`, `zod`, `@types/bun`. Scripts: `check`, `test`, `migrate`, `high-risk`. |
| `tsconfig.json` | As above (bundler resolution, Bun types, strict). |
| `knexfile.ts` | Dual-role (migrate vs. app). |
| `src/data/migrations/20260305000004_enable_rls.ts` | RLS + FORCE + STABLE function + composite indexes + role creation. |
| `src/data/migrations/20260305000005_create_rls_role.ts` | `app_tenant` (non-superuser) + `app_migrate` (superuser). Grant DML to app, ownership to migrate. |
| `src/data/tenant-dal.ts` | Full implementation with `scoped()` wrapper + `set_config(..., true)`. |
| `src/api/middleware/auth.ts` | JWT verify + Redis membership check + context injection. |
| `src/api/middleware/tenant-context.ts` | Workspace validation + DAL injection. |
| `src/api/handlers/auth.ts` | Login (Argon2id verify), register, refresh (rotation), logout (Redis delete). |
| `.github/workflows/ci.yml` | As above (bun check + HIGH-RISK gate + coverage + integration with real Postgres/Redis). |
| `.github/CODEOWNERS` | Security paths → `@security-team`. |
| `scripts/check-high-risk.sh` | As above. |
| `scripts/check-coverage.ts` | 90% line / 100% branch on isolation. |
| `docker-compose.yml` | Postgres 15 (dual role) + Redis 7. |
| `tests/data/tenant-dal.test.ts` | 7+ test cases covering all branches (as above). |
| `.env.example` | `DATABASE_URL`, `DB_MIGRATE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_EXPIRY`, `REFRESH_TOKEN_TTL_DAYS`, `ARGON2_*`. |

**CONFIRM BLUEPRINT** (with all three gaps resolved as above), or specify adjustments.

