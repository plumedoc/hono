# Built-in middleware reference

Each ships from its own subpath: `import { <name> } from 'hono/<path>'`.

| Import path | Export | Purpose |
| --- | --- | --- |
| `hono/cors` | `cors` | CORS headers. |
| `hono/logger` | `logger` | Request logging. |
| `hono/basic-auth` | `basicAuth` | HTTP Basic auth. |
| `hono/bearer-auth` | `bearerAuth` | Bearer-token auth. |
| `hono/jwt` | `jwt` | JWT verification. |
| `hono/jwk` | `jwk` | JWK-based verification. |
| `hono/secure-headers` | `secureHeaders` | Security headers (CSP, etc.). |
| `hono/csrf` | `csrf` | CSRF protection. |
| `hono/etag` | `etag` | ETag generation. |
| `hono/cache` | `cache` | Caching via the Web Cache API. |
| `hono/compress` | `compress` | gzip/deflate compression. |
| `hono/body-limit` | `bodyLimit` | Reject oversized bodies. |
| `hono/timeout` | `timeout` | Abort slow handlers. |
| `hono/timing` | `timing` | Server-Timing metrics. |
| `hono/pretty-json` | `prettyJSON` | Pretty-print JSON with `?pretty`. |
| `hono/request-id` | `requestId` | Attach a request id. |
| `hono/trailing-slash` | `trimTrailingSlash` / `appendTrailingSlash` | Normalize trailing slashes. |
| `hono/language` | `languageDetector` | Detect the request language. |
| `hono/method-override` | `methodOverride` | Override the HTTP method from form/header/query. |
| `hono/ip-restriction` | `ipRestriction` | Allow/deny by IP. |
| `hono/context-storage` | `contextStorage` / `getContext` | AsyncLocalStorage access to `c`. |
| `hono/combine` | `some` / `every` / `except` | Compose middleware conditionally. |
| `hono/jsx-renderer` | `jsxRenderer` | Wrap responses in a JSX layout. |
| `hono/powered-by` | `poweredBy` | Add an `X-Powered-By` header. |

## Custom middleware

```ts
import { createMiddleware } from 'hono/factory'

const auth = createMiddleware<{ Variables: { user: string } }>(async (c, next) => {
  const token = c.req.header('Authorization')
  if (!token) return c.text('Unauthorized', 401)
  c.set('user', await resolve(token))
  await next()
})
```

## Third-party

Community middleware lives under the `@hono/*` npm scope (installed separately):
`@hono/zod-validator`, `@hono/valibot-validator`, `@hono/swagger-ui`,
`@hono/oauth-providers`, `@hono/sentry`, and many more.
