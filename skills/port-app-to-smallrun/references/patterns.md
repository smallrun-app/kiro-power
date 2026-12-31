# What to search for, and what replaces it

## Functions and routing

| Search for | Change |
|---|---|
| `api/*.{js,ts,py,go}` with no framework, `export default function handler(req, res)` | Routes of one server. `req.query`, `req.body`, `res.status().json()` are helpers of the platform: Express has the same ones, plain Node does not |
| `netlify/functions/*`, `exports.handler = async (event)` | Routes that read the request. `event.queryStringParameters`, `event.body` (a string, sometimes base64) and the returned `{ statusCode, body }` need a rewrite |
| `functions/*` with `onRequest(context)`, `export default { fetch }` | Routes of one server. `context.env` bindings become environment variables or a store |
| `[id].js`, `[...slug].js` | Route parameters |
| `vercel.json`, `netlify.toml`, `_redirects`, `_headers`, `wrangler.toml` | Rewrites, redirects and headers move to the server. A static site needs them only if it used them |
| `runtime = "edge"`, `runtime: "edge"` | Remove it: the route runs on Node.js |
| `maxDuration`, `memory` in a function's config | Remove it |
| `waitUntil`, `after(` | A task in the process, with a `catch` |
| `x-vercel-ip-country`, `request.geo`, `cf-connecting-ip` | No location is given. The visitor's address is in `X-Forwarded-For` |

## State

| Search for | Change |
|---|---|
| `@vercel/postgres`, `@neondatabase/serverless`, `drizzle-orm/neon-http` | `database: postgres` in `smallrun.yaml`, and a normal driver such as `pg` that reads `DATABASE_URL`. The connection is local: no TLS option |
| `@planetscale/database` | `database: mysql` and `mysql2` |
| `@libsql/client` with a remote URL, `better-sqlite3` in `/tmp` | A SQLite file in a folder of the app |
| `@vercel/kv`, `@upstash/redis` | A table, or `cache: valkey` with a normal Redis client that reads `REDIS_URL`. The REST clients do not work with it |
| `@vercel/blob`, `@netlify/blobs`, `@replit/object-storage` | Files in a folder such as `data/uploads`, sent by a route of the app. Check the name of a file from a visitor: keep only a generated name, never a path |
| `/tmp/` | A folder of the app: `/tmp` is emptied at a restart |
| `mongodb+srv://` | `database: mongodb` and `MONGODB_URL` |
| `globalThis.prisma`, a pool of one connection | Works. One process needs no such guard |

The database shares the app's memory. For a small app prefer SQLite.

An outside database is reached only if it has an HTTP API. Supabase from the
browser goes on working; a server that opens a PostgreSQL connection to another
host does not.

## Scheduled jobs

Search for `crons` in `vercel.json`, `schedule(` and `[functions."x"] schedule`
for Netlify, `[triggers] crons`, `node-cron`, `setInterval`, a `crontab`.

SmallRun runs no schedule, and a timer in the process stops while the app
sleeps. Offer the user what fits:

| The job | Choice |
|---|---|
| Deletes old rows, refreshes a cache | Do it on a request: keep the time of the last run in the data, and run when it is due |
| Has to run at a time, and the app is public | Keep a scheduler elsewhere, such as a GitHub Actions `schedule`, that calls a route with a secret in a header. The call wakes the app. Compare the secret in constant time |
| Has to run at a time, and the app is private | A caller with no person cannot pass the sign-in. The job has to live somewhere else |

## Email and other services

| Search for | Change |
|---|---|
| `nodemailer`, `smtplib`, port 25, 465, 587 | The provider's HTTP API: SMTP is closed |
| `REPLIT_`, `REPL_`, `@replit/` | Remove. Replit's sign-in needs `replace-login-with-smallrun` |
| `VERCEL_URL`, `URL` from Netlify | `${app.url}` in `env` of `smallrun.yaml` |
| `process.env.VERCEL_ENV` | A variable of the app's own, or `NODE_ENV` |
