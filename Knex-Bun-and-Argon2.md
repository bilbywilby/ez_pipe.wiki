

| Date | Event |
|------|-------|
| **Mar 22, 2026** | Blog post: "Knex, the Garden, and the Long Road Back" — maintenance resumption confirmed |
| **Mar 23, 2026** | v3.2.0 (ESM exports fix, migration CLI fix, connection recovery) |
| **Mar 24, 2026** | v3.2.5–3.2.6 (ESM/module exports fixes) |
| **Apr 3, 2026** | v3.2.9 (Postgres `searchPath` SQL injection fix, `DELETE...LIMIT` support) |
| **May 2, 2026** | v3.2.10 (lodash bump, alias escaping) |
| **Jun 26, 2026** | **v3.3.0** (current stable) |

**Current stats (Nov 2026):** 20.7M weekly downloads, 12 stable releases in the past year, 127 commits from 47 contributors, 578 open issues (down from 1,079). The team's stated roadmap: "much improved TypeScript support, better dialect-specific query generation, more consistency in the API."

> **Verdict:** Knex is a safe choice for a new project in 2026. The "use Drizzle instead" advice from late 2025 is outdated. Stick with Knex as specified in the blueprint.

---

## Correction: Native Argon2 in Bun 1.4.1+

Bun 1.4.1 (Sep 4, 2026) shipped **`crypto.argon2`** as a built-in API. This eliminates the need for the `argon2` npm package (which requires native bindings that can be painful on Termux/aarch64):

```typescript
// BEFORE (argon2 npm package — native binding, needs compilation on aarch64):
import argon2 from 'argon2';
const hash = await argon2.hash(password, { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 });
const valid = await argon2.verify(hash, password);

// AFTER (Bun 1.4.1+ native — no native binding, works everywhere Bun runs):
import { hashPassword, verifyPassword } from 'bun';  // or crypto.argon2

const hash = await hashPassword(password, {
  variant: 'argon2id',
  memoryCost: 19456,   // KiB (19 MiB)
  timeCost: 2,
  parallelism: 1,
});
const valid = await verifyPassword(hash, password);
```

> **For the Termux target:** This is the correct choice. The `argon2` npm package requires `node-gyp` compilation on aarch64 Linux (inside proot-distro), which works but adds a build dependency. Bun's native `crypto.argon2` is compiled into the binary. **Drop `argon2` from `package.json` dependencies.**

---

## Critical Gap: `bun test` Does Not Enforce Branch Coverage

This is a **hard limitation** of the Bun test runner as of 1.4.4:

| Metric | `bun test --coverage` | `bunfig.toml` threshold |
|--------|----------------------|------------------------|
| Lines | ✅ Reported | ✅ Enforced (`coverageThreshold.lines`) |
| Functions | ✅ Reported | ✅ Enforced (`coverageThreshold.functions`) |
| Statements | ✅ Reported | ⚠️ Accepted but **not enforced** |
| **Branches** | ❌ **Not reported** | ❌ **Not enforced** |

The `branchCoverage` option exists in `node:test` (Bun's Node.js compatibility layer), but **not** in `bun test` itself.

### The Workaround for 100% Branch Coverage on Isolation Paths

You need a **post-test coverage script** that parses the LCOV output and checks branch coverage manually:

```toml
# bunfig.toml
[test]
coverage = true
coverageReporter = ["text", "lcov"]
coverageDir = "./coverage"
coverageSkipTestFiles = true
coverageThreshold = { lines = 0.9, functions = 0.9 }
coveragePathIgnorePatterns = [
  "dist/**",
  "src/client/**",       # SPA is tested separately
  "src/data/migrations/**",  # Migrations tested via integration
  "**/*.d.ts",
]
```

```typescript
// scripts/check-branch-coverage.ts
// Parses LCOV and enforces 100% branch coverage on isolation-critical files
// Run AFTER `bun test` (which produces coverage/lcov.info)

import { readFileSync } from 'fs';

const LCOV_FILE = 'coverage/lcov.info';
const ISOLATION_FILES = [
  'src/data/tenant-dal.ts',
  'src/api/middleware/tenant-context.ts',
  'src/api/middleware/auth.ts',
];

interface LcovRecord {
  file: string;
  branch: { hit: number; found: number };
}

function parseLcov(content: string): Map<string, LcovRecord> {
  const records = new Map<string, LcovRecord>();
  let current: LcovRecord | null = null;

  for (const line of content.split('\n')) {
    if (line.startsWith('SF:')) {
      current = { file: line.slice(3), branch: { hit: 0, found: 0 } };
      records.set(current.file, current);
    } else if (line.startsWith('BRDA:') && current) {
      // BRDA:line_id,block,branch,hit  (hit = '-' means not covered)
      const parts = line.slice(5).split(',');
      const hit = parts[3];
      current.branch.found++;
      if (hit !== '-' && parseInt(hit, 10) > 0) {
        current.branch.hit++;
      }
    } else if (line === 'end_of_record') {
      current = null;
    }
  }
  return records;
}

const records = parseLcov(readFileSync(LCOV_FILE, 'utf-8'));
let failed = false;

for (const file of ISOLATION_FILES) {
  const record = records.get(file);
  if (!record) {
    console.error(`❌ No coverage data for ${file}`);
    failed = true;
    continue;
  }

  const { hit, found } = record.branch;
  const pct = found > 0 ? (hit / found) * 100 : 100;

  if (pct < 100) {
    console.error(`❌ Branch coverage for ${file}: ${hit}/${found} (${pct.toFixed(1)}%) — required 100%`);
    failed = true;
  } else {
    console.log(`✓ ${file}: ${hit}/${found} branches (100%)`);
  }
}

if (failed) {
  process.exit(1);
}
console.log('✓ All isolation paths: 100% branch coverage');
```

> **CI integration:** Run `bun test` (produces LCOV), then `bun scripts/check-branch-coverage.ts` as a separate step. The `bunfig.toml` threshold handles the 90% line gate automatically (exits non-zero). The script handles the 100% branch gate.

---

## `bunfig.toml` (Complete)

```toml
# bunfig.toml

[install]
peer = false

[test]
coverage = true
coverageReporter = ["text", "lcov"]
coverageDir = "./coverage"
coverageSkipTestFiles = true
coverageThreshold = { lines = 0.9, functions = 0.9 }
coveragePathIgnorePatterns = [
  "dist/**",
  "src/client/**",
  "src/data/migrations/**",
  "**/*.d.ts",
  "node_modules/**",
]

[build]
target = "bun"
minify = true
sourcemap = "external"
```

---

## `src/pkg/config/index.ts` (Zod-Validated)

```typescript
// src/pkg/config/index.ts
import { z } from 'zod';

const envSchema = z.object({
  // Runtime
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().default(3000),

  // Database (app role — non-superuser, RLS applies)
  DATABASE_URL: z.string().url(),
  // Database (migrate role — superuser, for knex migrate only)
  DATABASE_MIGRATE_URL: z.string().url().optional(),

  // Redis
  REDIS_URL: z.string().url(),

  // JWT
  JWT_SECRET: z.string().min(64, 'JWT_SECRET must be at least 64 characters'),
  JWT_EXPIRY: z.string().default('15m'),
  REFRESH_TOKEN_TTL_DAYS: z.coerce.number().default(7),

  // Argon2id (Bun native crypto.argon2)
  ARGON2_MEMORY_COST: z.coerce.number().default(19456),  // 19 MiB
  ARGON2_TIME_COST: z.coerce.number().default(2),
  ARGON2_PARALLELISM: z.coerce.number().default(1),

  // Rate limiting
  RATE_LIMIT_MAX: z.coerce.number().default(100),        // requests per window
  RATE_LIMIT_WINDOW_MS: z.coerce.number().default(60000), // 1 minute

  // CORS (comma-separated origins)
  CORS_ORIGINS: z.string().default('http://localhost:5173'),
});

export type Env = z.infer<typeof envSchema>;

export const config: Env = envSchema.parse(process.env);

export const corsOrigins: string[] = config.CORS_ORIGINS.split(',').map(s => s.trim());
```

```typescript
// .env.example
NODE_ENV=development
PORT=3000
DATABASE_URL=postgres://app_tenant:dev_password@localhost:5432/xlean
DATABASE_MIGRATE_URL=postgres://app_migrate:migrate_password@localhost:5432/xlean
REDIS_URL=redis://localhost:6379
JWT_SECRET=replace-with-64-char-random-string-use-openssl-rand-hex-32
JWT_EXPIRY=15m
REFRESH_TOKEN_TTL_DAYS=7
ARGON2_MEMORY_COST=19456
ARGON2_TIME_COST=2
ARGON2_PARALLELISM=1
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW_MS=60000
CORS_ORIGINS=http://localhost:5173
```

---

## `src/pkg/errors/index.ts` (Domain & Security Errors)

```typescript
// src/pkg/errors/index.ts

export class AppError extends Error {
  constructor(
    message: string,
    public readonly status: number = 500,
    public readonly code: string = 'INTERNAL_ERROR',
    public readonly details?: Record<string, unknown>,
  ) {
    super(message);
    this.name = new.target.name;
  }
}

// ─── 4xx ───

export class BadRequestError extends AppError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 400, 'BAD_REQUEST', details);
  }
}

export class UnauthorizedError extends AppError {
  constructor(message: string = 'Unauthorized') {
    super(message, 401, 'UNAUTHORIZED');
  }
}

export class ForbiddenError extends AppError {
  constructor(message: string = 'Forbidden') {
    super(message, 403, 'FORBIDDEN');
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 404, 'NOT_FOUND');
  }
}

export class ConflictError extends AppError {
  constructor(message: string) {
    super(message, 409, 'CONFLICT');
  }
}

export class RateLimitError extends AppError {
  constructor(public readonly retryAfterMs: number) {
    super('Rate limit exceeded', 429, 'RATE_LIMITED');
  }
}

// ─── 5xx ───

export class InternalError extends AppError {
  constructor(message: string = 'Internal server error', cause?: unknown) {
    super(message, 500, 'INTERNAL_ERROR');
    this.cause = cause;
  }
}

export class DatabaseError extends AppError {
  constructor(message: string, cause?: unknown) {
    super(message, 503, 'DATABASE_ERROR');
    this.cause = cause;
  }
}
```

---

## `src/api/middleware/error-handler.ts` (Leak Prevention)

```typescript
// src/api/middleware/error-handler.ts
import { Request, Response, NextFunction } from 'express';
import { AppError, InternalError } from '../../pkg/errors';
import { logger } from '../../pkg/logger';
import { config } from '../../pkg/config';

/**
 * Global error handler.
 * //HIGH-RISK: This middleware controls what information leaks to clients.
 * In production, stack traces and internal error messages are NEVER exposed.
 */
export function errorHandler(
  err: Error,
  _req: Request,
  res: Response,
  _next: NextFunction,
): void {
  // Log the full error server-side (with stack trace)
  logger.error({
    message: err.message,
    stack: err.stack,
    code: err instanceof AppError ? err.code : 'UNKNOWN',
    url: _req.originalUrl,
    method: _req.method,
    userId: _req.context?.userId,
    workspaceId: _req.context?.workspaceId,
  });

  // Determine what to send to the client
  if (err instanceof AppError) {
    // Known domain error: safe to expose message + code
    res.status(err.status).json({
      error: {
        code: err.code,
        message: err.message,
        ...(err.details && config.NODE_ENV !== 'production' ? { details: err.details } : {}),
      },
    });
    return;
  }

  // Unknown error: generic message only (no stack, no internal details)
  const internal = new InternalError('Internal server error', err);
  res.status(500).json({
    error: {
      code: internal.code,
      message: internal.message,
    },
  });
}
```

> **The `//HIGH-RISK` annotation** on this file means any change to it requires `@security-team` approval in CI. The reason: a bug here could leak stack traces, SQL errors, or internal paths to unauthenticated clients.

---

## `src/api/middleware/rate-limit.ts` (Redis Token Bucket)

```typescript
// src/api/middleware/rate-limit.ts
import { Request, Response, NextFunction } from 'express';
import { redis } from '../../data/redis';
import { config } from '../../pkg/config';
import { RateLimitError } from '../../pkg/errors';

/**
 * Redis-backed token bucket rate limiter.
 * Key: rl:{userId or ip}:{route}
 *
 * //HIGH-RISK: Rate limiting is a security control.
 * Bypassing or misconfiguring this enables DoS and brute-force attacks.
 */
export function rateLimit(route: string) {
  return async (req: Request, res: Response, next: NextFunction): Promise<void> => {
    const key = `rl:${req.context?.userId ?? req.ip}:${route}`;
    const max = config.rateLimit.max;
    const windowMs = config.rateLimit.windowMs;

    try {
      // Atomic token bucket via Lua script (avoids race conditions)
      const result = await redis.eval(`
        local key = KEYS[1]
        local max = tonumber(ARGV[1])
        local window = tonumber(ARGV[2])
        local now = tonumber(ARGV[3])

        local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
        local tokens = tonumber(bucket[1])
        local last_refill = tonumber(bucket[2])

        if tokens == nil then
          tokens = max
          last_refill = now
        end

        -- Refill tokens based on elapsed time
        local elapsed = now - last_refill
        if elapsed > 0 then
          local refill = math.floor(elapsed * max / window)
          tokens = math.min(max, tokens + refill)
          last_refill = now
        end

        -- Consume one token
        if tokens > 0 then
          tokens = tokens - 1
          redis.call('HMSET', key, 'tokens', tokens, 'last_refill', last_refill)
          redis.call('EXPIRE', key, math.ceil(window / 1000))
          return {1, tokens}
        else
          redis.call('HMSET', key, 'tokens', tokens, 'last_refill', last_refill)
          redis.call('EXPIRE', key, math.ceil(window / 1000))
          local retry_ms = math.ceil((window / max) * 1000)
          return {0, retry_ms}
        end
      `, [key, max, windowMs, Date.now()]) as [number, number];

      const [allowed, value] = result;
      if (allowed === 1) {
        res.setHeader('X-RateLimit-Remaining', String(value));
        next();
      } else {
        res.setHeader('Retry-After', String(Math.ceil(value / 1000)));
        next(new RateLimitError(value));
      }
    } catch (err) {
      // Fail open on Redis error (log but don't block)
      // In production, consider fail-closed for auth routes
      console.error('Rate limiter Redis error:', err);
      next();
    }
  };
}
```

---

## `src/data/redis.ts`

```typescript
// src/data/redis.ts
import Redis from 'ioredis';
import { config } from '../pkg/config';

export const redis = new Redis(config.redis.url, {
  maxRetriesPerRequest: 3,
  retryStrategy(times: number) {
    const delay = Math.min(times * 200, 5000);
    return delay;
  },
});

redis.on('error', (err) => {
  console.error('Redis connection error:', err.message);
});

redis.on('connect', () => {
  console.log('Redis connected');
});
```

---

## `src/data/db.ts`

```typescript
// src/data/db.ts
import knex from 'knex';
import { config } from '../pkg/config';

export const db = knex({
  client: 'pg',
  connection: config.database.url,  // app_tenant role (non-superuser, RLS applies)
  pool: {
    min: 2,
    max: 10,
    acquireTimeoutMillis: 10_000,
  },
  migrations: {
    directory: './src/data/migrations',
  },
});
```

---

## The Exact Migration Schemas

```typescript
// src/data/migrations/20260305000001_create_workspaces.ts
import type { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  await knex.schema.createTable('workspaces', (t) => {
    t.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    t.string('name', 255).notNullable();
    t.string('slug', 100).notNullable().unique();
    t.timestamp('created_at').notNullable().defaultTo(knex.fn.now());
    t.timestamp('updated_at').notNullable().defaultTo(knex.fn.now());
  });
}

export async function down(knex: Knex): Promise<void> {
  await knex.schema.dropTableIfExists('workspaces');
}
```

```typescript
// src/data/migrations/20260305000002_create_users_and_members.ts
import type { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  await knex.schema.createTable('users', (t) => {
    t.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    t.string('email', 255).notNullable().unique();
    t.string('password_hash', 255).notNullable();  // Argon2id hash
    t.string('display_name', 100).notNullable();
    t.timestamp('created_at').notNullable().defaultTo(knex.fn.now());
    t.timestamp('updated_at').notNullable().defaultTo(knex.fn.now());
  });

  await knex.schema.createTable('workspace_members', (t) => {
    t.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    t.uuid('workspace_id').notNullable().references('id').inTable('workspaces').onDelete('CASCADE');
    t.uuid('user_id').notNullable().references('id').inTable('users').onDelete('CASCADE');
    t.enum('role', ['owner', 'admin', 'member', 'viewer']).notNullable().defaultTo('member');
    t.timestamp('created_at').notNullable().defaultTo(knex.fn.now());
    t.unique(['workspace_id', 'user_id']);
  });

  // Composite index for RLS performance
  await knex.schema.raw(`
    CREATE INDEX idx_members_workspace ON workspace_members(workspace_id);
    CREATE INDEX idx_members_user ON workspace_members(user_id);
  `);
}

export async function down(knex: Knex): Promise<void> {
  await knex.schema.dropTableIfExists('workspace_members');
  await knex.schema.dropTableIfExists('users');
}
```

```typescript
// src/data/migrations/20260305000003_create_articles_and_audit_logs.ts
import type { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  await knex.schema.createTable('articles', (t) => {
    t.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    t.uuid('workspace_id').notNullable().references('id').inTable('workspaces').onDelete('CASCADE');
    t.uuid('author_id').notNullable().references('id').inTable('users');
    t.string('title', 500).notNullable();
    t.text('content').notNullable();
    t.enum('status', ['draft', 'published', 'archived']).notNullable().defaultTo('draft');
    t.timestamp('created_at').notNullable().defaultTo(knex.fn.now());
    t.timestamp('updated_at').notNullable().defaultTo(knex.fn.now());
  });

  await knex.schema.createTable('audit_logs', (t) => {
    t.uuid('id').primary().defaultTo(knex.raw('gen_random_uuid()'));
    t.uuid('workspace_id').notNullable().references('id').inTable('workspaces').onDelete('CASCADE');
    t.uuid('actor_id').notNullable().references('id').inTable('users');
    t.string('action', 100).notNullable();  // e.g. "article.create", "article.delete"
    t.string('resource_type', 50).notNullable();  // e.g. "article", "workspace"
    t.uuid('resource_id').nullable();
    t.jsonb('metadata').nullable();  // Before/after state (redacted)
    t.string('ip_address', 45).nullable();  // IPv4 or IPv6
    t.timestamp('timestamp').notNullable().defaultTo(knex.fn.now());
  });
}

export async function down(knex: Knex): Promise<void> {
  await knex.schema.dropTableIfExists('audit_logs');
  await knex.schema.dropTableIfExists('articles');
}
```

```typescript
// src/data/migrations/20260305000004_enable_rls.ts
import type { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  // STABLE function (avoids the VOLATILE current_setting performance trap)
  await knex.raw(`
    CREATE OR REPLACE FUNCTION current_workspace_id() RETURNS uuid
    LANGUAGE sql STABLE AS $$
      SELECT current_setting('app.workspace_id', true)::uuid
    $$;
  `);

  const tables = ['workspaces', 'users', 'workspace_members', 'articles', 'audit_logs'];

  for (const table of tables) {
    await knex.raw(`ALTER TABLE ${table} ENABLE ROW LEVEL SECURITY`);
    await knex.raw(`ALTER TABLE ${table} FORCE ROW LEVEL SECURITY`);
    await knex.raw(`
      CREATE POLICY tenant_isolation ON ${table}
        FOR ALL
        USING (workspace_id = current_workspace_id())
        WITH CHECK (workspace_id = current_workspace_id());
    `);
  }

  // Composite indexes (workspace_id FIRST)
  await knex.raw(`CREATE INDEX idx_articles_ws_id ON articles(workspace_id, id)`);
  await knex.raw(`CREATE INDEX idx_articles_ws_created ON articles(workspace_id, created_at DESC)`);
  await knex.raw(`CREATE INDEX idx_audit_ws_ts ON audit_logs(workspace_id, timestamp DESC)`);
}

export async function down(knex: Knex): Promise<void> {
  const tables = ['workspaces', 'users', 'workspace_members', 'articles', 'audit_logs'];
  for (const table of tables) {
    await knex.raw(`DROP POLICY IF EXISTS tenant_isolation ON ${table}`);
    await knex.raw(`ALTER TABLE ${table} NO FORCE ROW LEVEL SECURITY`);
    await knex.raw(`ALTER TABLE ${table} DISABLE ROW LEVEL SECURITY`);
  }
  await knex.raw(`DROP FUNCTION IF EXISTS current_workspace_id()`);
}
```

```typescript
// src/data/migrations/20260305000005_create_roles.ts
import type { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  await knex.raw(`
    DO $$ BEGIN
      IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'app_tenant') THEN
        CREATE ROLE app_tenant LOGIN;
      END IF;
      IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'app_migrate') THEN
        CREATE ROLE app_migrate SUPERUSER LOGIN;
      END IF;
    END $$;
  `);

  const tables = ['workspaces', 'users', 'workspace_members', 'articles', 'audit_logs'];
  for (const table of tables) {
    await knex.raw(`GRANT SELECT, INSERT, UPDATE, DELETE ON ${table} TO app_tenant`);
    await knex.raw(`ALTER TABLE ${table} OWNER TO app_migrate`);
  }
  await knex.raw(`GRANT USAGE ON SCHEMA public TO app_tenant`);
  await knex.raw(`GRANT USAGE ON SEQUENCE workspaces_id_seq TO app_tenant`);
}

export async function down(knex: Knex): Promise<void> {
  // Roles are not dropped (production safety)
}
```

---

## `src/api/handlers/articles.ts` (Tenant-Scoped CRUD)

```typescript
// src/api/handlers/articles.ts
import { Router, Request, Response, NextFunction } from 'express';
import { z } from 'zod';
import { BadRequestError, NotFoundError } from '../../pkg/errors';
import { logger } from '../../pkg/logger';

const router = Router();

const createArticleSchema = z.object({
  title: z.string().min(1).max(500),
  content: z.string().min(1),
  status: z.enum(['draft', 'published', 'archived']).default('draft'),
});

const updateArticleSchema = createArticleSchema.partial();

// GET /api/workspaces/:workspaceId/articles
router.get('/', async (req: Request, res: Response, next: NextFunction) => {
  try {
    const dal = req.dal!;
    const articles = await dal.getArticles();
    res.json({ articles });
  } catch (err) { next(err); }
});

// GET /api/workspaces/:workspaceId/articles/:id
router.get('/:id', async (req: Request, res: Response, next: NextFunction) => {
  try {
    const dal = req.dal!;
    const article = await dal.getArticle(req.params.id);
    if (!article) throw new NotFoundError('Article');
    res.json({ article });
  } catch (err) { next(err); }
});

// POST /api/workspaces/:workspaceId/articles
router.post('/', async (req: Request, res: Response, next: NextFunction) => {
  try {
    const data = createArticleSchema.parse(req.body);
    const dal = req.dal!;
    const article = await dal.createArticle({
      ...data,
      author_id: req.context!.userId,
    });

    // Audit log
    await dal.audit({
      action: 'article.create',
      resource_type: 'article',
      resource_id: article.id,
      actor_id: req.context!.userId,
      metadata: { title: article.title },
    });

    res.status(201).json({ article });
  } catch (err) {
    if (err instanceof z.ZodError) {
      throw new BadRequestError('Validation failed', { errors: err.flatten() });
    }
    next(err);
  }
});

// PATCH /api/workspaces/:workspaceId/articles/:id
router.patch('/:id', async (req: Request, res: Response, next: NextFunction) => {
  try {
    const data = updateArticleSchema.parse(req.body);
    const dal = req.dal!;
    const article = await dal.updateArticle(req.params.id, data);
    if (!article) throw new NotFoundError('Article');
    res.json({ article });
  } catch (err) {
    if (err instanceof z.ZodError) {
      throw new BadRequestError('Validation failed', { errors: err.flatten() });
    }
    next(err);
  }
});

// DELETE /api/workspaces/:workspaceId/articles/:id
router.delete('/:id', async (req: Request, res: Response, next: NextFunction) => {
  try {
    const dal = req.dal!;
    const deleted = await dal.deleteArticle(req.params.id);
    if (!deleted) throw new NotFoundError('Article');
    res.status(204).send();
  } catch (err) { next(err); }
});

export default router;
```

---

## `src/api/routes.ts` (Central Router)

```typescript
// src/api/routes.ts
import { Router } from 'express';
import { authenticate } from './middleware/auth';
import { tenantContext } from './middleware/tenant-context';
import { rateLimit } from './middleware/rate-limit';
import healthRouter from './handlers/health';
import authRouter from './handlers/auth';
import articlesRouter from './handlers/articles';

const router = Router();

// Public routes
router.use('/health', healthRouter);
router.use('/auth', rateLimit('auth'), authRouter);

// Protected routes (auth + tenant context)
router.use('/workspaces/:workspaceId/articles',
  authenticate,
  tenantContext,
  rateLimit('articles'),
  articlesRouter,
);

export default router;
```

---

## `src/index.ts` (Entry Point)

```typescript
// src/index.ts
import express from 'express';
import cors from 'cors';
import routes from './api/routes';
import { errorHandler } from './api/middleware/error-handler';
import { config, corsOrigins } from './pkg/config';
import { logger } from './pkg/logger';
import { db } from './data/db';
import { redis } from './data/redis';

const app = express();

// Body parsing
app.use(express.json({ limit: '1mb' }));

// CORS
app.use(cors({
  origin: corsOrigins,
  credentials: true,
}));

// Routes
app.use('/api', routes);

// Static SPA (Vite build output)
if (config.NODE_ENV === 'production') {
  app.use(express.static('./dist/client'));
  app.get('*', (_req, res) => res.sendFile('./dist/client/index.html'));
}

// Global error handler (MUST be last)
app.use(errorHandler);

// Graceful shutdown
const server = app.listen(config.port, () => {
  logger.info({ port: config.port, env: config.NODE_ENV }, 'Server started');
});

process.on('SIGTERM', async () => {
  logger.info('SIGTERM received, shutting down');
  server.close();
  await db.destroy();
  redis.disconnect();
  process.exit(0);
});

process.on('unhandledRejection', (reason) => {
  logger.error({ reason }, 'Unhandled rejection');
});
```

---

## `src/pkg/logger/index.ts` (Structured Logging)

```typescript
// src/pkg/logger/index.ts
import pino from 'pino';
import { config } from '../config';

export const logger = pino({
  level: config.NODE_ENV === 'production' ? 'info' : 'debug',
  ...(config.NODE_ENV === 'development' && {
    transport: { target: 'pino-pretty', options: { colorize: true } },
  }),
  redact: {
    paths: [
      'req.headers.authorization',
      '*.password',
      '*.password_hash',
      '*.token',
      '*.refresh_token',
    ],
    censor: '[REDACTED]',
  },
});
```

---

## `src/client/lib/api-client.ts` (React SPA)

```typescript
// src/client/lib/api-client.ts

const BASE_URL = import.meta.env.VITE_API_URL ?? '';

interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, unknown>;
  };
}

export class ApiClient {
  private accessToken: string | null = null;
  private refreshToken: string | null = null;

  setTokens(access: string, refresh: string): void {
    this.accessToken = access;
    this.refreshToken = refresh;
  }

  private async request<T>(path: string, options: RequestInit = {}): Promise<T> {
    const headers: HeadersInit = {
      'Content-Type': 'application/json',
      ...(this.accessToken ? { Authorization: `Bearer ${this.accessToken}` } : {}),
      ...options.headers,
    };

    const res = await fetch(`${BASE_URL}${path}`, { ...options, headers });

    if (res.status === 401 && this.refreshToken) {
      const refreshed = await this.refresh();
      if (refreshed) {
        return this.request<T>(path, options);  // Retry once
      }
    }

    if (!res.ok) {
      const body = await res.json() as ApiError;
      throw new Error(body.error.message);
    }

    if (res.status === 204) return undefined as T;
    return res.json() as Promise<T>;
  }

  private async refresh(): Promise<boolean> {
    try {
      const res = await fetch(`${BASE_URL}/api/auth/refresh`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ refresh_token: this.refreshToken }),
      });
      if (!res.ok) return false;
      const { access_token, refresh_token } = await res.json();
      this.setTokens(access_token, refresh_token);
      return true;
    } catch {
      return false;
    }
  }

  // ─── Auth ───
  login(email: string, password: string) {
    return this.request<{ access_token: string; refresh_token: string }>('/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ email, password }),
    });
  }

  logout(): Promise<void> {
    return this.request('/api/auth/logout', { method: 'POST' });
  }

  // ─── Articles ───
  getArticles(workspaceId: string) {
    return this.request<{ articles: unknown[] }>(`/api/workspaces/${workspaceId}/articles`);
  }

  createArticle(workspaceId: string, data: { title: string; content: string; status?: string }) {
    return this.request<{ article: unknown }>(`/api/workspaces/${workspaceId}/articles`, {
      method: 'POST',
      body: JSON.stringify(data),
    });
  }

  deleteArticle(workspaceId: string, id: string): Promise<void> {
    return this.request(`/api/workspaces/${workspaceId}/articles/${id}`, { method: 'DELETE' });
  }
}

export const api = new ApiClient();
```

---

## `src/api/handlers/health.ts`

```typescript
// src/api/handlers/health.ts
import { Router, Response } from 'express';
import { db } from '../../data/db';
import { redis } from '../../data/redis';

const router = Router();

// GET /api/health (liveness — always 200 if process is up)
router.get('/', (_req: Request, res: Response) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// GET /api/health/ready (readiness — checks DB + Redis)
router.get('/ready', async (_req: Request, res: Response) => {
  try {
    await db.raw('SELECT 1');
    await redis.ping();
    res.json({ status: 'ready', db: 'ok', redis: 'ok' });
  } catch (err) {
    res.status(503).json({ status: 'not_ready', error: (err as Error).message });
  }
});

export default router;
```

---

## The `//HIGH-RISK` Annotation Strategy

| File | Annotation | Reason |
|------|-----------|--------|
| `src/data/tenant-dal.ts` | `//HIGH-RISK: Tenant isolation boundary. All queries must be scoped.` | A bug here = cross-tenant data leak |
| `src/api/middleware/auth.ts` | `//HIGH-RISK: Authentication gate. Token verification and session validation.` | A bug here = unauthorized access |
| `src/api/middleware/tenant-context.ts` | `//HIGH-RISK: Workspace validation. Prevents cross-tenant URL access.` | A bug here = tenant A reads tenant B |
| `src/api/middleware/error-handler.ts` | `//HIGH-RISK: Information leak prevention. Controls client-facing error output.` | A bug here = stack traces / SQL errors exposed |
| `src/api/middleware/rate-limit.ts` | `//HIGH-RISK: DoS and brute-force protection.` | A bug here = unlimited attack surface |
| `src/data/migrations/20260305000004_enable_rls.ts` | `//HIGH-RISK: Database-level tenant isolation policy.` | A bug here = RLS bypassed |
| `scripts/check-high-risk.sh` | `//HIGH-RISK: Security gate enforcement.` | A bug here = gate bypassed |

> **The rule:** Any PR that modifies a file containing `//HIGH-RISK` requires at least one approval from `@security-team` (enforced via `CODEOWNERS` + the CI script). The annotation is a **marker**, not a comment — it's machine-scanned.

---

## `package.json` (Complete)

```json
{
  "name": "xlean",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "bun --watch src/index.ts",
    "dev:client": "cd src/client && bunx vite",
    "build": "bun build src/index.ts --outdir dist --target bun --minify && cd src/client && bunx vite build",
    "check": "bun check",
    "test": "bun test",
    "test:isolation": "bun test tests/data/tenant-dal.test.ts",
    "test:branches": "bun test && bun scripts/check-branch-coverage.ts",
    "lint": "eslint src/ tests/ --ext .ts",
    "migrate": "bunx knex migrate:latest --knexfile knexfile.ts",
    "migrate:rollback": "bunx knex migrate:rollback --knexfile knexfile.ts",
    "high-risk": "./scripts/check-high-risk.sh"
  },
  "dependencies": {
    "express": "^5.1.0",
    "knex": "^3.3.0",
    "ioredis": "^5.6.0",
    "jsonwebtoken": "^9.0.2",
    "zod": "^3.25.0",
    "pino": "^9.6.0",
    "cors": "^2.8.5",
    "pg": "^8.16.0"
  },
  "devDependencies": {
    "@types/bun": "^1.4.4",
    "@types/express": "^5.0.0",
    "@types/jsonwebtoken": "^9.0.0",
    "@types/cors": "^2.8.17",
    "eslint": "^9.20.0",
    "typescript": "^5.8.0",
    "pino-pretty": "^13.0.0",
    "vite": "^6.3.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.5.0"
  },
  "engines": {
    "bun": ">=1.4.4"
  }
}
```

> **No `argon2` dependency.** Bun 1.4.1+ has native `crypto.argon2`. No `bcrypt`. No `argon2` native binding.

---

## The `Dockerfile` (Production)

```dockerfile
# Multi-stage: build client, then production image
FROM oven/bun:1.4.4 AS client-build
WORKDIR /app/src/client
COPY src/client/package.json src/client/bun.lockb ./
RUN bun install --frozen-lockfile
COPY src/client/ .
RUN bunx vite build

FROM oven/bun:1.4.4 AS production
WORKDIR /app
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile --production
COPY src/ ./src/
COPY knexfile.ts ./
COPY --from=client-build /app/src/client/dist ./dist/client
COPY scripts/ ./scripts/

# Non-root user
USER bun
ENV NODE_ENV=production
EXPOSE 3000

CMD ["bun", "src/index.ts"]
```

---

## What's Still Missing (Phase 3 Scope)

| Item | Status |
|------|--------|
| `src/client/App.tsx` + `main.tsx` + Tailwind config | Phase 3 (UI) |
| `vite.config.ts` for the SPA | Phase 3 |
| `Dockerfile` for CI (separate from production) | Phase 3 |
| `scripts/audit_repo.py` (Python audit) | Phase 3 |
| Integration test setup (test DB, seed data) | Phase 3 |
| `src/api/handlers/auth.ts` full implementation (register, login, refresh, logout) | Phase 2 |
| Workspace management endpoints (create workspace, invite members) | Phase 3 |
| Webhook / notification system | Phase 4 |
| Search (full-text or vector) | Phase 4 |

**CONFIRM BLUEPRINT** to proceed to Phase 2 (Manifest & Config: `package.json`, `tsconfig.json`, `bunfig.toml`, `knexfile.ts`, `.env.example`, `Dockerfile`, `docker-compose.yml`, CI workflow — all finalized and ready to commit).

