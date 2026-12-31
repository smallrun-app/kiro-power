# Find the login code, and read the headers

## What to search for

| Stack | Search for |
|---|---|
| Any | `password`, `bcrypt`, `argon2`, `scrypt`, `jsonwebtoken`, `jwt`, `Set-Cookie`, `session`, `csrf`, `/login`, `/logout`, `/callback`, `/reset`, `user_id`, `owner_id`, `created_by` |
| Node.js | `passport`, `express-session`, `cookie-session`, `next-auth`, `@auth/`, `getServerSession`, `auth(`, `lucia`, `better-auth`, `@clerk/`, `middleware.ts` |
| Python | `flask_login`, `login_required`, `current_user`, `django.contrib.auth`, `request.user`, `AUTH_USER_MODEL`, `allauth`, `OAuth2PasswordBearer` |
| PHP | `Auth::`, `auth()`, `middleware('auth')`, Breeze, Jetstream, Sanctum, `$_SESSION`, `password_verify` |
| .NET | `AddAuthentication`, `[Authorize]`, `UserManager`, `SignInManager`, `User.Identity` |
| Go | `gorilla/sessions`, `scs`, `oauth2.Config`, a middleware that puts a user in the context |
| Elixir | `fetch_current_user`, `phx.gen.auth`, `Ueberauth`, `Guardian` |
| Replit | `X-Replit-User-Id`, `REPL_ID`, `replitAuth`, `openid-client` |

In a framework with its own user model, keep the model and replace only the part
that finds the current user: a middleware and authentication backend in Django,
a guard in Laravel, an authentication handler in ASP.NET Core. The rest of the
code, such as `request.user` or `Auth::user()`, then stays as it is.

## Read the headers

| Language | The id | The name |
|---|---|---|
| Node.js | `req.headers["x-smallrun-user-id"]` | `Buffer.from(req.headers["x-smallrun-user-name"] ?? "", "latin1").toString()` |
| Next.js | `(await headers()).get("x-smallrun-user-id")` | `Buffer.from(h.get("x-smallrun-user-name") ?? "", "latin1").toString()` |
| Python | `request.headers.get("X-SmallRun-User-Id")` | `request.headers.get("X-SmallRun-User-Name", "").encode("latin-1").decode()` |
| PHP | `$_SERVER['HTTP_X_SMALLRUN_USER_ID'] ?? null` | `$_SERVER['HTTP_X_SMALLRUN_USER_NAME'] ?? ''` |
| .NET | `Request.Headers["X-SmallRun-User-Id"]` | As it is |
| Go | `r.Header.Get("X-SmallRun-User-Id")` | As it is |

An empty id is the same as none.
