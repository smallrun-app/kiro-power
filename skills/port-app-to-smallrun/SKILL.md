---
name: port-app-to-smallrun
description: Change an existing web project so that it runs on SmallRun as one long-running server. Finds the parts written for Vercel, Netlify, Cloudflare, Lovable, Bolt or Replit (serverless functions, edge handlers, hosted databases, key-value and blob stores, cron entries), replaces them in the code, moves the data, and proves the result locally before a deploy. Use it when the user wants to move or port a repository to SmallRun, or when a SmallRun deploy fails because the project was written for a serverless platform. Not for new apps and not for other hosts.
---

# Port an app to SmallRun

A project written for a serverless platform assumes many short-lived copies,
storage behind an API, and a scheduler. On SmallRun one server process runs,
keeps its files, sleeps when nobody uses it, and has no scheduler. This skill
finds each such assumption in the repository and changes it.

## 1. Take the inventory

Read the code before you change anything. Search the whole repository, not only
the files that a framework names. `references/patterns.md` lists what to search
for and what replaces it.

Write the result as a table, with a file and line for each row:

| Found | Where | On SmallRun | Change |
|---|---|---|---|
| `@vercel/kv` counter | `api/hit.js:1` | no such service | table in SQLite |

Leave out what works as it is. A Next.js, Nuxt, SvelteKit, Astro or Remix
project runs its own server, so its routes need no rewrite: only the platform
packages, the edge runtime settings and the cron entries do.

Stop and say so if the project cannot run there:

- it needs a job at a fixed time, and none of the choices in
  `references/patterns.md` under "Scheduled jobs" is good enough;
- it needs a worker that runs around the clock: workers sleep with the app;
- it needs more than 2 GB of memory, or a TCP or UDP port of its own;
- it talks to an outside service over anything but HTTP and HTTPS, such as a
  database on another host or an SMTP server, and that cannot be replaced.

## 2. Agree on the plan

Show the table and ask only what the code cannot answer:

- where the existing data is, and whether it has to move;
- what to do with each scheduled job;
- whether the app keeps its own login. Keep it unless the user wants it gone;
  then use the skill `replace-login-with-smallrun` after the port works.

Wait for the answer. Work on a branch, so the old deployment can go on.

## 3. Change the code

One concern for each commit, in this order:

1. **One server.** Put loose functions (`api/*.js`, `netlify/functions/*`)
   behind one HTTP server, with the same paths, methods and status codes. Carry
   over rewrites, redirects and headers from the platform's config file. Listen
   on `process.env.PORT`, or the language's equivalent, over plain HTTP.
2. **State.** Move hosted stores to SQLite or files, or to one database declared
   in `smallrun.yaml`. Files the app writes are kept, except in `/tmp` and
   `/run`, so code that writes to `/tmp` because it had no other place has to
   write elsewhere.
3. **Schema.** Run the migrations at startup, and make them safe to run again:
   there is no shell on the server.
4. **Work after the response.** `waitUntil` and `after` become a normal
   background task in the process, with its errors logged.
5. **Settings.** List each environment variable that the code reads. Drop the
   ones the old platform set by itself. The app has to start when a secret is
   missing, and fail only where it uses it, because a secret can be set only
   once the app exists. Never write a value in `smallrun.yaml` or in the chat.
6. **Clean up.** Remove the platform's packages, config files and build
   plugins that nothing uses any more.

Write a `smallrun.yaml` only if the project needs one: a database, a cache,
environment variables, a build or start command that is not found by itself.
Write no Dockerfile.

## 4. Move the data

`references/data.md` has the steps: export over the old platform's own tool,
import at startup into empty tables only, compare the counts, then remove the
export from the project.

## 5. Prove it locally

Run the project's own tests first. Then check what a port usually breaks:

1. Start it as it will run, with only `PORT` set. It answers, with no secret.
2. Call each route in the inventory, and compare the status and the body with
   the old deployment or the old code.
3. Write a record, stop the process, start it again. The record is still there.
4. Start it a second time on the same data. The migrations do not fail.
5. Search again for every pattern of step 1. Nothing is left, or you can say why.

Report each check with its result. If one could not be run, say so.

## 6. Deploy

Tell the user which files go to SmallRun, and who can open a new app: it is
public unless its first deploy says `visibility: private`. Then deploy with the
SmallRun tools of this plugin, and repeat checks 2 and 3 at the new address.
The error of a failed deploy carries a `next_action`; the `docs` tool has every
manifest field and limit. Do not switch the domain or stop the old deployment:
that is the user's step, when the new one has the data.
