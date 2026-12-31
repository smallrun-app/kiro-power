---
name: replace-login-with-smallrun
description: Remove an app's own login (passwords, sessions, OAuth callbacks, Auth.js, Passport, Devise, Replit Auth and similar) and read the signed-in person from SmallRun's identity headers instead, without losing the existing users, their records or their roles. Use it when the user asks to drop or replace the login of an app that runs, or will run, on SmallRun. Do not use it only because an app has a login, and not for apps on other hosts.
---

# Replace an app's login with SmallRun's sign-in

SmallRun signs a visitor in before the request reaches the app, and adds who
they are as headers. The app then needs no password table, session or callback.
The risk is in what hangs on the old login: records that belong to a user id,
roles, API tokens, and the checks that ran inside the login code. This skill
moves those, then removes the login.

## 1. Check that it fits

Read the code first, then tell the user if one of these holds, and wait:

- **The app also runs somewhere else.** Anyone can send these headers to a
  server that is not behind SmallRun. Such a copy needs the old login.
- **Programs call it:** API tokens, webhooks, a mobile app, a scheduled call.
  On a private app a caller with no person does not get past the sign-in.
  Either the app stays public and those routes keep their own check, or the
  callers move.
- **Users with no email address in the data,** or two users with the same one.
  They cannot be matched by themselves.
- **People outside may sign up by themselves.** Then the app stays public, and
  a visitor signs in through a link.

## 2. Map the old login

List each place with file and line. `references/find-login-code.md` has what to
search for.

- where the current user is read (`req.user`, `getServerSession`,
  `current_user`, `session["user_id"]`);
- every table and column that holds a user id;
- roles and permissions, and where they are set;
- the first administrator: how is that one made?
- checks inside the login flow: blocked users, an allow-list, an email that has
  to be confirmed, terms that were accepted;
- CSRF protection, and whether it depends on the session;
- routes with no login at all, and the health check.

Show the list and the plan before you change code.

## 3. Add the new identity beside the old one

Do this in one function, and have all of the app call it.

| Header | Use |
|---|---|
| `X-SmallRun-User-Id` | Who it is. Store this one: it does not change |
| `X-SmallRun-User-Email` | Verified address. For display, and once for matching |
| `X-SmallRun-User-Name` | For display. Can be empty: show the email then |

The name is UTF-8. Python and Node read headers as Latin-1, so decode it again;
`references/find-login-code.md` has the line for each language.

Keep the app's own user id as the key of every other table. Add one column,
`smallrun_id`, that is unique and can be null. Then, for a request:

1. **No `X-SmallRun-User-Id`:** an anonymous visitor. Never fall back to an old
   cookie or to a header or query parameter of another name.
2. **A user with this `smallrun_id`:** that is the person.
3. **No such user, but one whose email is the same,** compared without regard to
   case, **and whose `smallrun_id` is null:** set it, in one statement that also
   checks that it is still null. This happens once for each person.
4. **Otherwise** a new user, with the lowest role.

Two rules that are easy to get wrong:

- A user whose `smallrun_id` is already set is never matched by email again. An
  address can pass to another person. If the email column is unique, step 4 fails
  for the next person with that address: refuse with a clear page, or drop the
  constraint. Never let it end in an error 500.
- Carry over the checks of the old login. A user who was blocked stays blocked:
  test that after the matching, on every request.

Match by email only if the old app had confirmed its addresses. If anyone could
register any address, an old record may not belong to the owner of that address:
ask the user, and leave administrators to be linked by hand.

## 4. Move the rest

- **Roles** stay in the app's data. SmallRun decides who gets in, not what a
  person may do. Never derive a role from the domain of an email address.
- **The first administrator:** an environment variable with one email address,
  used only while there is no administrator, then stored by id.
- **CSRF protection stays.** The SmallRun session is a cookie, and other apps
  under the same parent domain count as the same site, so `SameSite` does not
  stop them. If the old token lived in the removed session, check instead that
  the `Origin` header of each request that changes something has the
  same host as the request's `Host`, and refuse it when it differs or is
  missing.
- **Sign-out** is a link to `/.smallrun/logout`. **Sign-in** on a public app is
  a link to `/.smallrun/login?next=<path>`. Build no route for either.
- **Routes for everyone** and the health check have to work with no headers.
- **Local development** has no headers. Add a stand-in that runs only when a
  variable such as `DEV_USER_EMAIL` is set, and refuse to start with it in
  production. SmallRun does not say that it is production: set the variable that
  the check reads, such as `APP_ENV: production`, under `env` in
  `smallrun.yaml`.

## 5. Remove the old login

Remove routes, pages, middleware, packages, secrets and tests of the old login.
Keep the password and session columns in this version. They go in a later
version, when the user has seen that people get in: a rollback brings back the
code, not a dropped column.

## 6. Prove it

Run these against the app on your machine, with the headers sent by hand, and
report each result:

| Check | Expected |
|---|---|
| No headers, on a page that needs a person | Refused, or the anonymous view |
| An old session cookie and no headers | The same |
| A new id with the email of an old user, in other letter case | The old user, with the old records and role |
| Another id with the same email, after that | A new user or a refusal, never the old one |
| A blocked user's email | Refused |
| A new person | A user with the lowest role |
| A name such as "José" | Shown right |
| A POST with a foreign `Origin` | Refused |
| Two first requests of one person at the same time | One user |

Then search for the old names again: nothing reads the old session.

## 7. Deploy

The headers come only with a protection that knows the person. With `password`
or `ip` they never come. An app for a team is private; a public app gets the
headers only from a visitor who signed in. Say which one fits, and change
visibility or protection with the SmallRun tools only when the user agrees.
After the deploy the user signs in once and checks that their old records are
there, before anyone else is invited.
