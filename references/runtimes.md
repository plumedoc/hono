# Runtime entrypoints reference

The same app; only the entrypoint changes.

| Runtime | Entrypoint |
| --- | --- |
| Cloudflare Workers | `export default app` |
| Cloudflare Pages | `import { handle } from 'hono/cloudflare-pages'` |
| Bun | `export default app` (or `Bun.serve({ fetch: app.fetch })`) |
| Deno | `Deno.serve(app.fetch)` |
| Node.js | `import { serve } from '@hono/node-server'; serve({ fetch: app.fetch, port: 3000 })` |
| Vercel | `import { handle } from 'hono/vercel'; export const GET = handle(app)` |
| AWS Lambda | `import { handle } from 'hono/aws-lambda'; export const handler = handle(app)` |
| Lambda@Edge | `import { handle } from 'hono/lambda-edge'` |
| Netlify | `import { handle } from 'hono/netlify'` |
| Service Worker | `import { handle } from 'hono/service-worker'` |

## Static files

`serveStatic` comes from the runtime adapter (file access is platform-specific):

```ts
import { serveStatic } from 'hono/bun'                 // hono/cloudflare-workers, hono/deno, ...
app.use('/static/*', serveStatic({ root: './' }))
```

## Bindings (Cloudflare)

```ts
type Bindings = { MY_KV: KVNamespace; DB: D1Database }
const app = new Hono<{ Bindings: Bindings }>()
app.get('/', async (c) => c.json(await c.env.DB.prepare('SELECT 1').all()))
```

## Connection info & WebSockets

Adapters expose `getConnInfo` (client IP/port) and, where supported,
`upgradeWebSocket` (Cloudflare/Deno) or `createBunWebSocket` (Bun).
