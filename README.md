# SmallRun for Kiro

SmallRun runs small server apps that an agent writes, each at its own web
address. Ask Kiro for an app, and it deploys the app to SmallRun from its
files. SmallRun builds it, keeps its data across restarts, and signs visitors
in, so the app needs no login code.

This power is made by SmallRun, a paid service with a free trial. It has two
skills that work in your project, and the SmallRun MCP server.

## Skills

- **`port-app-to-smallrun`** changes a project written for Vercel, Netlify,
  Cloudflare, Lovable, Bolt or Replit so that it runs as one long-running
  server. It lists the serverless functions, hosted stores and scheduled jobs
  it finds, agrees on the changes with you, makes them, and checks the result
  on your machine. Try: "Port this Vercel project to SmallRun."
- **`replace-login-with-smallrun`** removes an app's own login and reads the
  signed-in person from the request headers instead. It keeps the existing
  users, their records and their roles, and the CSRF protection. Try: "Replace
  this app's login with SmallRun's sign-in."

Both change and test code locally first, and need no SmallRun account for that.

## MCP server

With the server, `https://api.smallrun.app/mcp`, the agent can:

- deploy an app and follow its deployment;
- read an app's status and logs, and roll it back;
- list and restore backups;
- start, stop, resize and delete an app;
- make an app public or private, protect it, and invite people to it;
- list an account's apps, limits and app slots.

A new app is public: anyone with its address can open it. Ask for a private
app, and only you and the people you invite get in.

The power also has a short overview for the agent (`dev.kiro/INSTRUCTIONS.md`).
It has no steering files, hooks or scripts.

## Connect

In the Kiro IDE, open a project and select Kiro Settings in the activity bar.
In its Powers section, choose Add Custom Power, then Import power from a
repository URL, and enter `https://github.com/smallrun-app/kiro-power`. Kiro
opens the browser when it connects to the `smallrun` server.

You sign in to SmallRun in the browser and approve the connection; a new
account is opened at that step. The connection appears as an access token in
the SmallRun console under Account, where you revoke it.

Kiro signs in with its own client metadata document, so nothing secret is
stored in the power. This needs Kiro IDE 1.4.178 or Kiro CLI 3.2.0, or later.

## Configuration

None. Secret values for your apps, such as API keys, are entered in the
SmallRun console on the app's Secrets page, never through the agent.

## Links

- Documentation: https://www.smallrun.app/docs/agents/
- Support: https://www.smallrun.app/contact/
- Privacy policy: https://www.smallrun.app/privacy/
- Terms of service: https://www.smallrun.app/terms/

## License

The files of this power are under the MIT license (see `LICENSE`). The
license does not cover the SmallRun service, which has its own terms, or the
SmallRun name and logo.
