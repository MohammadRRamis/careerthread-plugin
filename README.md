# CareerThread

Bring your own agent to maintain career evidence, discover jobs, build structured CVs, and complete authorized applications.

Start with the [friends onboarding guide](https://careerthread.pages.dev/getting-started) for ChatGPT, Claude, Codex, and Claude Code.

## Install in Claude

Open Claude's Plugins page, choose **Add → Add marketplace → Add from a repository**, and enter `MohammadRRamis/careerthread-plugin`. Open the CareerThread marketplace, add the CareerThread plugin, and connect using your invited Google account. The plugin bundles all five skills and the hosted MCP connection; no server URL or project checkout is needed. Plugins installed on your Claude account also sync to compatible Claude Code versions signed in to the same account.

## Install in Claude Code

Run this in your terminal:

```sh
claude plugin install careerthread --marketplace MohammadRRamis/careerthread-plugin
```

For older clients, add the marketplace and install separately:

```sh
claude plugin marketplace add MohammadRRamis/careerthread-plugin
claude plugin install careerthread@careerthread
```

Start a new session, open `/mcp`, and authenticate CareerThread with your invited Google account. The five bundled skills become available alongside the MCP tools.

## Install in Codex

Add the marketplace:

```sh
codex plugin marketplace add MohammadRRamis/careerthread-plugin
codex plugin add careerthread@careerthread
codex mcp login careerthread --oauth-client-registration cimd
```

Sign in with your invited Google account in the browser opened by the last command. Start a new Codex session, then ask the agent to run CareerThread onboarding. In the desktop app, the installed plugin is available in the plugin directory. No application checkout or database credentials are needed.

## Other MCP clients

Connect to `https://careerthread-api.fly.dev/mcp` using OAuth. The server exposes standard Streamable HTTP tools and discovery metadata. The bundled skills are portable instructions; installation support varies by client. Codex is the primary tested plugin client.

Without installed skills, call `account`, `get_guidance` with `topic: "onboarding"`, `schemas`, and `read_career`. Read the `career`, `cv`, `jobs`, or `applications` guidance before that task. The `cv` response includes the full CV rules, provenance requirements, and PDF review workflow. These are the same sanitized instructions shipped in this plugin.

## What runs where

Your agent supplies AI, search, local file reading, and compatible browser tools. CareerThread supplies private records, schema/policy checks, and PDF rendering. Application automation requires a working browser connection. PDF download URLs expire after five minutes; stored PDFs expire after seven days.

## Try it

- Help me import the facts in this CV into my career profile
- Find five current jobs that fit my evidence and preferences, and explain the gaps
- Tailor a CV for this job description and fix the layout findings
- Apply to this job using its validated CV
- Prepare this application for review, without submitting it

Invitations are required during the beta. Never share passwords or database access with an agent. Authenticated tools only access the connected account.

[Privacy policy](https://careerthread.pages.dev/privacy)
