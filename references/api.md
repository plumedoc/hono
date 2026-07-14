# Context & Request API reference

## `c.req` (HonoRequest)

| Member | Description |
| --- | --- |
| `c.req.param(name?)` | One path param, or all as an object. |
| `c.req.query(name?)` | One query value, or all. |
| `c.req.queries(name)` | Repeated query values as `string[]`. |
| `c.req.header(name?)` | A request header, or all. |
| `c.req.json()` | Parse a JSON body (async). |
| `c.req.text()` | Body as text (async). |
| `c.req.parseBody()` | Form body as an object, files included (async). |
| `c.req.formData()` | Standard `FormData` (async). |
| `c.req.arrayBuffer()` / `blob()` | Raw body (async). |
| `c.req.valid(target)` | Validated data for `'json'|'form'|'query'|'param'|'header'|'cookie'`. |
| `c.req.path` / `method` / `url` / `routePath` | Request metadata. |
| `c.req.raw` | The underlying Web `Request`. |

## Response helpers

| Helper | Description |
| --- | --- |
| `c.text(body, status?, headers?)` | `text/plain`. |
| `c.json(obj, status?, headers?)` | `application/json`. |
| `c.html(html, status?, headers?)` | `text/html`. |
| `c.body(data, status?, headers?)` | Arbitrary body. |
| `c.redirect(location, status?)` | Redirect (default 302). |
| `c.notFound()` | Invoke the app's 404 handler. |
| `c.newResponse(body, status?, headers?)` | Build a `Response` directly. |
| `c.status(code)` / `c.header(name, value)` | Set status/header before returning. |
| `c.render(content)` / `c.setRenderer(fn)` | Layout rendering. |

## State & platform

| Member | Description |
| --- | --- |
| `c.set(key, value)` / `c.get(key)` / `c.var` | Typed per-request variables. |
| `c.env` | Platform bindings / env vars. |
| `c.executionCtx` | e.g. `waitUntil` on Workers. |
| `c.error` | The error caught by `onError`, if any. |
| `c.res` | The current `Response` (mutable). |

## Cookies

```ts
import { getCookie, setCookie, deleteCookie } from 'hono/cookie'
getCookie(c, 'session'); setCookie(c, 'session', 'v', { httpOnly: true })
```

## Exported types

`Env`, `Handler`, `MiddlewareHandler`, `Next`, `Context`, `HonoRequest`,
`ValidationTargets`, `InferRequestType`, `InferResponseType`, `ClientRequestOptions`
(from `hono` / `hono/client`).
