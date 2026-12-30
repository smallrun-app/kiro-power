# SmallRun for Kiro

SmallRun runs small server apps that an agent writes, each at its own web
address. Ask Kiro for an app, and it deploys the app to SmallRun from its
files. SmallRun builds it, keeps its data across restarts, and signs visitors
in, so the app needs no login code.

This power adds the SmallRun MCP server, `https://api.smallrun.app/mcp`.
With it the agent can:

- deploy an app and follow its deployment;
- read an app's status and logs, and roll it back;
- list and restore backups;
- start, stop, resize and delete an app;
- make an app public or private, protect it, and invite people to it;
- list an account's apps, limits and app slots.

A new app is public: anyone with its address can open it. Ask for a private
app, and only you and the people you invite get in.

Besides the server, the power has a short overview for the agent
(`dev.kiro/INSTRUCTIONS.md`). It has no skills, steering files or hooks.

## Connect

In the Kiro IDE, open the Powers panel, choose Add Custom Power, then Import
power from a repository URL, and enter
`https://github.com/smallrun-app/kiro-power`. Kiro opens the browser when it
connects to the `smallrun` server.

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
