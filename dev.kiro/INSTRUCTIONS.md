# SmallRun

SmallRun runs small server apps at their own address,
`https://<app>.smallrun.org`. Use this power when the user wants a web app or
internal tool to run on SmallRun, or asks about an app that runs there.

- Read the `docs` tool's summary before you write the app or guess a
  `smallrun.yaml` field, a limit or what an error means.
- `deploy` takes every file of the app each time. If it returns before the
  deployment finished, call `deployment` until it has.
- A new app is public. Before the first deploy of a team app without its own
  login, recommend a private one and wait for the answer, unless the user
  already said who may open it.
- Never ask for a secret's value: the user enters it in the SmallRun console,
  on the app's Secrets page.
- Delete an app or restore a backup only after the user confirmed that app.

Two skills change code in the user's project, before any deploy:

- `port-app-to-smallrun`: the user wants a project written for a serverless
  platform or an app builder to run on SmallRun.
- `replace-login-with-smallrun`: only when the user asks to replace an app's
  own login. Otherwise keep that login.
