# CLAUDE.md - AI Assistant Guide for sync-playground

## Project Overview

This is a **Next.js 16 + TypeScript + Replicache** application demonstrating real-time offline-first synchronization between client and server. It functions as a GitHub repository and pull request browser with real-time sync capabilities.

**Purpose**: Showcase Replicache's Client View Record (CVR) strategy for efficient client-server data synchronization with GitHub API integration.

## Tech Stack

- **Framework**: Next.js 16.0.1 (App Router)
- **Frontend**: React 19.2.0, Tailwind CSS 4
- **Sync Engine**: Replicache 15.3.0 (offline-first)
- **Database**: Turso/LibSQL (serverless SQLite)
- **APIs**: GitHub GraphQL API
- **URL State**: nuqs 2.7.3
- **Validation**: Zod 4.1.12
- **TypeScript**: Strict mode enabled

## Directory Structure

```
/
├── app/                          # Next.js App Router
│   ├── page.tsx                  # Homepage - repository list
│   ├── layout.tsx                # Root layout with global styles
│   ├── [owner]/[name]/page.tsx   # Dynamic route - PR list for repo
│   ├── components/               # React components
│   │   ├── SyncProvider.tsx      # Replicache context provider
│   │   ├── Repos.tsx             # Repository list with filters
│   │   ├── PRs.tsx               # Pull requests list with search
│   │   ├── PRItem.tsx            # Editable PR item
│   │   ├── ResetButton.tsx       # Clear local cache
│   │   └── BackButton.tsx        # Navigation helper
│   └── gh-sync/                  # GitHub sync implementation
│       ├── index.ts              # Sync definition (queries/mutations)
│       ├── transaction.ts        # Database transaction wrapper
│       ├── gql.ts                # GitHub GraphQL client
│       ├── pull/route.ts         # GET endpoint for pull sync
│       └── push/route.ts         # POST endpoint for push sync
│
├── sync/                         # Reusable sync library
│   ├── sync.ts                   # defineSync() API & types
│   ├── pull.ts                   # Pull logic (server → client)
│   ├── push.ts                   # Push logic (client → server)
│   ├── client/core.ts            # Replicache client setup
│   └── sync.test-d.ts            # Type tests with Vitest
│
├── public/                       # Static assets
│
└── Configuration files:
    ├── package.json              # Dependencies & scripts
    ├── tsconfig.json             # TypeScript config (@/* alias)
    ├── next.config.ts            # Next.js config
    ├── eslint.config.mjs         # ESLint flat config
    └── postcss.config.mjs        # Tailwind CSS setup
```

## Core Concepts

### Replicache Sync Architecture

**Three-way sync flow**:
```
Client (IndexedDB) ←→ Server (LibSQL) ←→ GitHub API
```

1. **Pull**: Server sends delta patches based on CVR version
2. **Local Mutation**: Client optimistically updates IndexedDB
3. **Push**: Client sends mutations to server for persistence
4. **Sync**: Subsequent pull picks up canonical state

### Database Schema

#### `clients` table
Tracks individual browser clients and their mutation progress:
```sql
id TEXT PRIMARY KEY
client_group_id TEXT
last_mutation_id INTEGER
last_modified TEXT
```

#### `client_groups` table
Groups clients together (same user across devices):
```sql
id TEXT PRIMARY KEY
cvr_version INTEGER
last_modified TEXT
client_last_mutation_ids TEXT  -- JSON
```

#### `cvr_entries` table
Client Visibility Records - tracks what each client should see:
```sql
client_group_id TEXT
key TEXT
version INTEGER
sync_sequence INTEGER
PRIMARY KEY (client_group_id, key)
```

### Sync Definition Pattern

All sync logic is defined in `app/gh-sync/index.ts` using `defineSync()`:

```typescript
const sync = defineSync<Transaction>()({
  schemaVersion: 1,
  cvrStrategy: "auto",

  queries: (q) => ({
    queryName: q<Params, ReturnType>({
      local: async (tx, params) => {
        // Runs in browser with IndexedDB access
        // Used for query subscriptions
      },
      remote: async (tx, params) => {
        // Runs on server with database access
        // Returns Entry[] with version numbers
      }
    })
  }),

  mutations: (m) => ({
    mutationName: m<MutationArgs>({
      local: async (tx, params) => {
        // Optimistic local update
      },
      remote: async (tx, params) => {
        // Server-side execution (source of truth)
      }
    })
  })
})
```

### Entry Format

All synced data uses this format:
```typescript
type Entry<T> = {
  key: string        // Composite key e.g., "repo/torvalds/linux"
  value: T           // Typed data
  version: number    // Timestamp for CVR tracking
  deleted: boolean   // Soft delete flag
}
```

### Key Naming Convention

Keys follow hierarchical patterns:
- `repo/{owner}/{id}` - Repository entries
- `pr/{owner}/{name}/{id}` - Pull request entries

## API Routes

### POST `/gh-sync/pull`
**Purpose**: Pull data from server to client (Replicache protocol)

**Request**:
```typescript
{
  pullVersion: 1
  profileID: string
  clientGroupID: string
  cookie: {
    order: number              // CVR version
    schemaVersion: number
    lastQueriedAt?: string
  } | null
}
```

**Response**:
```typescript
{
  cookie: JSONValue
  lastMutationIDChanges: Record<ClientID, number>
  patch: PatchOperation[]      // Only changed entries
}
```

### POST `/gh-sync/push`
**Purpose**: Push mutations from client to server

**Request**:
```typescript
{
  pushVersion: 1
  profileID: string
  clientGroupID: string
  mutations: Array<{
    clientID: string
    id: number
    name: string
    args: unknown
  }>
}
```

**Response**: `{ ok: true }`

## Common Patterns & Conventions

### 1. Component Query Subscription Pattern

```typescript
// app/components/Repos.tsx
export function Repos() {
  const client = useSyncClient()
  const [repos, setRepos] = useState<Repo[]>([])

  useEffect(() => {
    const unsubscribe = client.subscribe({
      query: "getRepos",
      params: { owner: "torvalds", first: 20 },
      onData: (data) => setRepos(data)
    })
    return unsubscribe  // Cleanup
  }, [client, owner])

  return <div>{/* render repos */}</div>
}
```

### 2. Mutation Pattern

```typescript
// app/components/PRItem.tsx
const handleSave = async (title: string) => {
  await client.mutate.updatePRTitle({
    owner,
    name,
    prId,
    title
  })
  client.pull()  // Refresh to get server state
}
```

### 3. URL State Management (nuqs)

```typescript
import { useQueryStates, parseAsString } from "nuqs"

const [filters, setFilters] = useQueryStates({
  repoSearch: parseAsString.withDefault(""),
  privacy: parseAsStringEnum(["PUBLIC", "PRIVATE"])
})
```
**Benefits**: Shareable URLs, back button support, deep linking

### 4. Transaction Pattern

All database operations use the transaction wrapper:
```typescript
// app/gh-sync/transaction.ts
const result = await transact(async (tx: Transaction) => {
  const client = await tx.getClient(clientId)
  await tx.batchSetClients([client])
  return someValue
})
```

### 5. GitHub GraphQL Integration

```typescript
// app/gh-sync/gql.ts
const data = await gqlQuery<ResponseType>({
  query: `query { ... }`,
  variables: { owner, name }
})
```
Uses `GITHUB_TOKEN` from environment variables.

## Important Conventions

### TypeScript

- **Strict mode enabled**: All code must be type-safe
- **No `any` types**: Use `unknown` and validate with Zod
- **Import alias**: Use `@/` for root-relative imports
- **Type inference**: Let TypeScript infer return types when possible

### React Component Style

- **Functional components only**: No class components
- **Named exports**: Components use named exports
- **Hooks at top**: All hooks before any logic
- **Early returns**: Handle loading/error states first

### Styling

- **Tailwind CSS 4**: Use utility classes
- **Dark mode support**: Use `dark:` variants
- **Responsive**: Mobile-first with `sm:`, `md:` breakpoints
- **Color palette**: Zinc for neutrals, Blue for accents

### Error Handling

- **Zod validation**: All API inputs validated with Zod schemas
- **Transaction rollback**: Database errors roll back automatically
- **Network resilience**: Replicache handles offline/online automatically
- **User feedback**: Show loading states and error messages

## Environment Variables

Required in `.env.local`:
```bash
GITHUB_TOKEN=<GitHub Personal Access Token>
TURSO_DATABASE_URL=<Turso database URL>
TURSO_AUTH_TOKEN=<Turso auth token>
```

**GitHub Token Scopes**: `public_repo`, `read:user`

## Development Workflow

### Start Development Server
```bash
pnpm dev
# Opens on http://localhost:3000
```

### Build for Production
```bash
pnpm build
pnpm start
```

### Linting
```bash
pnpm lint
```

### Type Testing
```bash
vitest  # Runs type tests in sync/sync.test-d.ts
```

## Common Tasks for AI Assistants

### Adding a New Query

1. Define in `app/gh-sync/index.ts`:
```typescript
queries: (q) => ({
  getNewData: q<{ param: string }, DataType>({
    local: async (tx, { param }) => {
      const entries = await tx.scan({ prefix: `data/${param}` })
      return entries.map(e => e.value)
    },
    remote: async (tx, { param }) => {
      const data = await gqlQuery<DataType>({ ... })
      return [{
        key: `data/${param}/${data.id}`,
        value: data,
        version: Date.now(),
        deleted: false
      }]
    }
  })
})
```

2. Subscribe in component:
```typescript
const [data, setData] = useState([])
useEffect(() => {
  return client.subscribe({
    query: "getNewData",
    params: { param: "value" },
    onData: setData
  })
}, [client])
```

### Adding a New Mutation

1. Define in `app/gh-sync/index.ts`:
```typescript
mutations: (m) => ({
  updateData: m<{ id: string; value: string }>({
    local: async (tx, { id, value }) => {
      await tx.set(`data/${id}`, { id, value })
    },
    remote: async (tx, { id, value }) => {
      await gqlQuery({
        query: `mutation { updateData(id: $id, value: $value) }`,
        variables: { id, value }
      })
    }
  })
})
```

2. Call in component:
```typescript
await client.mutate.updateData({ id: "123", value: "new" })
client.pull()
```

### Adding a New Page

1. Create `app/new-route/page.tsx`:
```typescript
import { SyncProvider } from "@/app/components/SyncProvider"

export default function NewPage() {
  return (
    <SyncProvider>
      <div className="container mx-auto p-4">
        <h1 className="text-2xl font-bold">New Page</h1>
        {/* Your components */}
      </div>
    </SyncProvider>
  )
}
```

2. Add navigation link in appropriate component

### Adding a New Component

1. Create in `app/components/NewComponent.tsx`:
```typescript
"use client"

import { useSyncClient } from "./SyncProvider"

export function NewComponent() {
  const client = useSyncClient()
  // Component logic
  return <div>...</div>
}
```

2. Export from component file (named export)

### Debugging Sync Issues

1. **Check CVR entries**:
```sql
SELECT * FROM cvr_entries WHERE client_group_id = 'xxx'
```

2. **Monitor pending mutations**:
```typescript
const pending = client.pendingMutations
console.log("Pending:", pending)
```

3. **Force pull**:
```typescript
await client.pull()
```

4. **Reset client cache**:
```typescript
await client.reset()  // Clears IndexedDB
```

5. **Check network logs**: Look for `/gh-sync/pull` and `/gh-sync/push` requests

## Performance Considerations

### Best Practices

1. **Use CVR Strategy**: Default "auto" strategy sends only changed data
2. **Batch Queries**: Combine multiple queries in single pull
3. **Limit Query Results**: Add pagination (first: N) parameters
4. **Debounce Searches**: Use debounce for text search filters
5. **Memoize Components**: Use React.memo for expensive renders

### Optimization Checklist

- [ ] Queries return only necessary fields
- [ ] Mutations are idempotent (can be replayed safely)
- [ ] Components unsubscribe on unmount
- [ ] Search inputs are debounced
- [ ] Large lists use pagination
- [ ] IndexedDB scans use prefix filtering

## Security Considerations

### Never Do

- ❌ Expose `GITHUB_TOKEN` to client
- ❌ Allow arbitrary GraphQL queries from client
- ❌ Skip Zod validation on API routes
- ❌ Trust client-provided version numbers
- ❌ Allow cross-client data access without ClientGroupID

### Always Do

- ✅ Validate all inputs with Zod schemas
- ✅ Use transaction wrapper for database operations
- ✅ Sanitize user-provided search terms
- ✅ Check authentication (when implemented)
- ✅ Rate limit GitHub API calls

## Gotchas & Common Mistakes

### 1. Forgetting "use client" Directive

Replicache requires browser APIs (IndexedDB):
```typescript
"use client"  // Required for components using useSyncClient()

import { useSyncClient } from "./SyncProvider"
```

### 2. Not Cleaning Up Subscriptions

Always return unsubscribe function:
```typescript
useEffect(() => {
  const unsubscribe = client.subscribe(...)
  return unsubscribe  // Critical!
}, [])
```

### 3. Mutation Ordering

Mutations execute in order per client but may interleave across clients. Design mutations to be commutative when possible.

### 4. Version Number Collisions

Use `Date.now()` or incrementing counters for version numbers. Collisions cause missed updates.

### 5. Key Naming

Keys must be unique across all entry types. Use prefixes:
- ✅ `repo/owner/id`, `pr/owner/name/id`
- ❌ `id` (conflicts across types)

### 6. IndexedDB Limits

Browser storage is limited. Consider:
- Pagination for large datasets
- Cleanup of old entries
- User-initiated cache clearing (ResetButton)

### 7. CVR Entry Growth

CVR entries grow over time. Implement cleanup strategy for old entries or use manual CVR strategy for small datasets.

## Testing

### Type Tests

Located in `sync/sync.test-d.ts`:
```typescript
import { expectTypeOf } from "vitest"

expectTypeOf(client.query.getRepos)
  .parameter(0)
  .toMatchTypeOf<{ owner: string }>()
```

Run with: `vitest`

### Manual Testing Checklist

- [ ] Queries return correct data
- [ ] Mutations update server state
- [ ] Optimistic updates show immediately
- [ ] Offline mutations queue and sync on reconnect
- [ ] Multiple tabs stay in sync
- [ ] Search/filter updates work
- [ ] Reset button clears cache
- [ ] Navigation preserves state in URL

## Troubleshooting

### Build Errors

**Issue**: TypeScript errors in sync types
**Fix**: Check query/mutation parameter types match definitions

**Issue**: Module not found
**Fix**: Ensure `@/*` imports use correct paths from root

### Runtime Errors

**Issue**: "Replicache is not defined"
**Fix**: Add `"use client"` to component

**Issue**: Mutations not syncing
**Fix**: Check `/gh-sync/push` endpoint logs, verify mutation names match

**Issue**: Data not updating
**Fix**: Call `client.pull()` after mutations, check CVR version increments

### GitHub API Errors

**Issue**: 401 Unauthorized
**Fix**: Check `GITHUB_TOKEN` in `.env.local`, verify scopes

**Issue**: Rate limiting
**Fix**: Implement caching, reduce poll frequency

## Resources

- **Replicache Docs**: https://doc.replicache.dev/
- **Next.js Docs**: https://nextjs.org/docs
- **GitHub GraphQL API**: https://docs.github.com/en/graphql
- **Turso Docs**: https://docs.turso.tech/
- **Tailwind CSS**: https://tailwindcss.com/docs

## Key Files Reference

| File | Purpose | When to Modify |
|------|---------|----------------|
| `app/gh-sync/index.ts` | Sync definition | Adding queries/mutations |
| `app/gh-sync/transaction.ts` | DB wrapper | Changing schema/adding DB methods |
| `app/components/SyncProvider.tsx` | Replicache setup | Changing sync config |
| `sync/sync.ts` | Type definitions | Extending sync API |
| `sync/pull.ts` | Pull logic | Changing sync protocol |
| `sync/push.ts` | Push logic | Changing mutation handling |

## Version History

- **Current**: Next.js 16.0.1, React 19.2.0, Replicache 15.3.0
- **Schema Version**: 1 (defined in `app/gh-sync/index.ts`)

---

**Last Updated**: 2025-11-17
**Maintainer**: See git history for contributors
