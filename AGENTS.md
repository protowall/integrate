# ProtoWall Integration Guide for Coding Agents

You are integrating ProtoWall origin secret verification into a web application. ProtoWall is a reverse proxy that sits in front of prototypes, handling authentication and NDA acceptance. The prototype itself does not need any changes to work with ProtoWall. This integration is optional and adds an extra layer of security by rejecting requests that don't come through the ProtoWall proxy.

## What you are doing

Adding a middleware check that verifies an `x-protowall-secret` header on every incoming request. If the header is missing or doesn't match, the request is rejected with a 403. This ensures the prototype can only be accessed through ProtoWall, not directly.

## Environment variable

The app needs one environment variable:

```
PROTOWALL_SECRET=pw_proj_<value-from-protowall-dashboard>
```

Add this to:
- `.env` or `.env.local` (for local development)
- The hosting platform's environment variable settings (Vercel, Render, Railway, Heroku, etc.)
- Do NOT commit the actual secret value to the repo

If the project has a `.env.example` or similar template, add the variable there with a placeholder:

```
PROTOWALL_SECRET=your-protowall-origin-secret
```

## Integration by framework

Detect the framework from the project's dependencies and file structure, then apply the matching integration below. If the framework is not listed, follow the general pattern at the end.

### Express (Node.js)

Look for: `express` in package.json, `app.use()` patterns.

Add as early as possible in the middleware chain, before routes:

```javascript
app.use((req, res, next) => {
  if (req.headers['x-protowall-secret'] !== process.env.PROTOWALL_SECRET)
    return res.status(403).send('Forbidden');
  next();
});
```

### Fastify (Node.js)

Look for: `fastify` in package.json.

```javascript
fastify.addHook('onRequest', (request, reply, done) => {
  if (request.headers['x-protowall-secret'] !== process.env.PROTOWALL_SECRET) {
    reply.code(403).send({ error: 'Forbidden' });
    return;
  }
  done();
});
```

### Hono (Node.js / Bun / Cloudflare Workers)

Look for: `hono` in package.json.

```javascript
app.use('*', async (c, next) => {
  if (c.req.header('x-protowall-secret') !== process.env.PROTOWALL_SECRET)
    return c.text('Forbidden', 403);
  await next();
});
```

For Cloudflare Workers, use `c.env.PROTOWALL_SECRET` instead of `process.env`.

### Next.js

Look for: `next` in package.json, `next.config` files, `app/` or `pages/` directories.

Create or update `middleware.ts` (or `middleware.js`) in the project root:

```typescript
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  if (request.headers.get('x-protowall-secret') !== process.env.PROTOWALL_SECRET) {
    return new NextResponse('Forbidden', { status: 403 });
  }
  return NextResponse.next();
}
```

If a `middleware.ts` already exists, add the ProtoWall check at the top of the existing middleware function, before any other logic.

### Nuxt

Look for: `nuxt` in package.json, `nuxt.config` files.

Create `server/middleware/protowall.ts`:

```typescript
export default defineEventHandler((event) => {
  if (getHeader(event, 'x-protowall-secret') !== process.env.PROTOWALL_SECRET) {
    throw createError({ statusCode: 403, statusMessage: 'Forbidden' });
  }
});
```

### SvelteKit

Look for: `@sveltejs/kit` in package.json.

Create or update `src/hooks.server.ts`:

```typescript
import type { Handle } from '@sveltejs/kit';
import { error } from '@sveltejs/kit';

export const handle: Handle = async ({ event, resolve }) => {
  if (event.request.headers.get('x-protowall-secret') !== process.env.PROTOWALL_SECRET) {
    throw error(403, 'Forbidden');
  }
  return resolve(event);
};
```

If `hooks.server.ts` already exists, add the check at the top of the existing `handle` function.

### Remix

Look for: `@remix-run` in package.json.

Add to the root loader or create a middleware in `app/middleware.ts` (Remix v2+):

For Remix v2 with middleware support, create `app/middleware.ts`:

```typescript
import type { unstable_MiddlewareFunction } from '@remix-run/node';

export const middleware: unstable_MiddlewareFunction = async ({ request }, next) => {
  if (request.headers.get('x-protowall-secret') !== process.env.PROTOWALL_SECRET) {
    return new Response('Forbidden', { status: 403 });
  }
  return next();
};
```

For older Remix, add to the root loader in `app/root.tsx`:

```typescript
export const loader = ({ request }: LoaderFunctionArgs) => {
  if (request.headers.get('x-protowall-secret') !== process.env.PROTOWALL_SECRET) {
    throw new Response('Forbidden', { status: 403 });
  }
  return null;
};
```

### Flask (Python)

Look for: `flask` in requirements.txt or pyproject.toml, `@app.route` patterns.

```python
import os

@app.before_request
def verify_protowall():
    if request.headers.get('X-Protowall-Secret') != os.environ['PROTOWALL_SECRET']:
        abort(403)
```

### FastAPI (Python)

Look for: `fastapi` in requirements.txt or pyproject.toml.

```python
import os
from fastapi.responses import JSONResponse

PROTOWALL_SECRET = os.environ["PROTOWALL_SECRET"]

@app.middleware("http")
async def verify_protowall(request, call_next):
    if request.headers.get("x-protowall-secret") != PROTOWALL_SECRET:
        return JSONResponse(status_code=403, content={"error": "Forbidden"})
    return await call_next(request)
```

### Django (Python)

Look for: `django` in requirements.txt or pyproject.toml, `settings.py`, `wsgi.py`.

Create `protowall_middleware.py` in the project root or app directory:

```python
import os
from django.http import HttpResponseForbidden

class ProtoWallMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response
        self.secret = os.environ['PROTOWALL_SECRET']

    def __call__(self, request):
        if request.META.get('HTTP_X_PROTOWALL_SECRET') != self.secret:
            return HttpResponseForbidden('Forbidden')
        return self.get_response(request)
```

Add to `MIDDLEWARE` in `settings.py` as the first entry:

```python
MIDDLEWARE = [
    'protowall_middleware.ProtoWallMiddleware',
    # ... existing middleware
]
```

### Ruby on Rails

Look for: `Gemfile`, `config/routes.rb`, `app/controllers`.

Create `app/middleware/protowall_middleware.rb`:

```ruby
class ProtowallMiddleware
  def initialize(app)
    @app = app
  end

  def call(env)
    if env['HTTP_X_PROTOWALL_SECRET'] != ENV['PROTOWALL_SECRET']
      [403, { 'Content-Type' => 'text/plain' }, ['Forbidden']]
    else
      @app.call(env)
    end
  end
end
```

Add to `config/application.rb`:

```ruby
config.middleware.insert_before 0, ProtowallMiddleware
```

### Go (net/http)

Look for: `go.mod`, `.go` files.

Wrap the existing handler:

```go
func protowallMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("X-Protowall-Secret") != os.Getenv("PROTOWALL_SECRET") {
            http.Error(w, "Forbidden", http.StatusForbidden)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

### General pattern (any framework)

If the framework is not listed above:

1. Find where incoming HTTP requests are handled (middleware layer, request pipeline, or entry point)
2. Add a check at the earliest possible point
3. Read the `x-protowall-secret` header from the request (header names are case-insensitive in HTTP)
4. Compare it to the `PROTOWALL_SECRET` environment variable
5. If they don't match, return a 403 Forbidden response
6. If they match, continue to the next handler

## After integration

1. Tell the user to set the `PROTOWALL_SECRET` environment variable with the value from their ProtoWall project dashboard
2. Test locally: requests without the header should get 403, requests with the correct header should work normally
3. Deploy and verify the same behavior in production

## Common issues

- Header names are case-insensitive in HTTP, but some frameworks normalize them differently. Use the framework's standard header access method.
- In serverless environments (Vercel, Cloudflare Workers), environment variables may be accessed differently than `process.env`. Check the platform docs.
- The middleware must run before any other request handling. If it runs after authentication or routing, some requests might bypass the check.
- Do not hardcode the secret value. Always read from environment variables.
