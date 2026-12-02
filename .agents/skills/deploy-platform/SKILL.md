---
name: deploy-platform
description: Deploy this AgentOS to Modal with Neon PostgreSQL through its scripts, turn on sign-in and check the live platform. Use when the person wants the platform live or in production, wants to redeploy or update what is deployed, or wants a production setting or credential changed.
---

# Deploy the platform on Modal

Your job is to get this repository running on Modal with sign-in on, and to show that it
works. [modal_app.py](../../../modal_app.py) builds the image from this checkout's
`Dockerfile` and runs it in one always-warm container; the database is a Neon PostgreSQL
project. The scripts in `scripts/modal/` do the work. The person signs in to the CLIs and
enters the secrets; you prepare the settings, run the scripts and check each result.

You are done when the deployed platform runs with `RUNTIME_ENV=prd`, `/health` answers,
`/agents` refuses a request with no token, and the AgentOS UI connects and gets an answer
from Super Agent. Say which of these you checked yourself and which the person told you.

Never print credentials or `MCP_CONNECT_SECRET`. The JWT verification key is public.

## 1. Tools and settings

- `modal` and `neonctl` are installed and signed in (`modal token new`, `neonctl auth`);
  sign-ins happen in the person's terminal. `python3` and `openssl` are present. Confirm
  the Modal workspace (`modal profile current`) and the Neon organization before creating
  anything.
- The scripts read `.env.production` before `.env`. Create it from `example.env` only if
  it is missing. It needs `OPENAI_API_KEY`, `NEON_ORG_ID` (`neonctl orgs list`), and what
  the agents need, for example `ANTHROPIC_API_KEY` or `CLAUDE_1_OAUTH_TOKEN` for `claude-1`.
  To use an existing database, fill in `DB_*` instead of `NEON_ORG_ID`.
- Leave `RUNTIME_ENV` unset or `prd`. Never upload `RUNTIME_ENV=dev`.

Before deploying, read [`app/sandbox.py`](../../../app/sandbox.py) and the `agents` list in
[`app/main.py`](../../../app/main.py). With a coding agent listed and `SANDBOX_ENABLED = True`,
the image's `SANDBOX_PROVIDER=agentcore` stops the API from starting until the AWS settings
in [docs/coding-agents.md](../../../docs/coding-agents.md#aws-agentcore-sandbox) are in
`.env.production`. Do that setup first, or deploy with sandboxes off and add them later.

## 2. First deploy or update

Look for an existing deployment first: `modal app list`, `NEON_PROJECT_ID` and `DB_HOST` in
the env file, `neonctl projects list`. A failed health check does not mean the resources are
gone. If one exists, go to "Updating" below; never create a second project to recover from a
failed deploy.

For a new one, tell the person what is created and billed (a Modal app with one always-warm
container, 2 CPU and 4 GB, and a Neon project) and that `./scripts/modal/down.sh` deletes
both, the database's data included. Then run:

```sh
./scripts/modal/up.sh
```

It creates the Neon project and saves `NEON_PROJECT_ID` and `DB_*` to the env file, writes
the `agentos-secrets` Modal secret, deploys, saves `AGENTOS_URL`
(`https://<workspace>--agentos.modal.run`), generates `MCP_CONNECT_SECRET`, then pauses for
the JWT verification key and deploys again with every key in the env file.

## 3. Sign-in

When `up.sh` shows the URL and asks for the key: in
[AgentOS](https://os.agno.com/?ref=modal-template), the person creates a **Live** connection
with that URL, enables JWT authorization for it and copies the public verification key into
the prompt. Run without a terminal, the script cannot ask: save the whole PEM as a quoted
multi-line `JWT_VERIFICATION_KEY` in `.env.production` and run `./scripts/modal/env-sync.sh`.
With `prd` and no key the API refuses to start.

For Claude and ChatGPT to connect over MCP, the client connects to `<AGENTOS_URL>/mcp` and
the person enters `MCP_CONNECT_SECRET` from the env file on the consent page. Coding clients
use `uvx agno connect --url <AGENTOS_URL>`.

## 4. Check it

A finished `modal deploy` is not a working deployment. Read `modal app logs agentos`, then:

- `/health` answers and `/docs` loads.
- `/agents` with no token is refused.
- The AgentOS UI connects and Super Agent answers the person. With sign-in on, a new person
  has the `member` role, which runs agents but not Super Agent; Super Agent needs the
  `platform` role. [Deploy to Modal](../../../README.md#deploy-to-modal) in the README says
  how to give it.
- With MCP set up: a POST to `/mcp` with no token is refused and the person's client
  connects. A plain `GET /mcp` shows nothing either way.

Production has its own database. Agents built by Super Agent locally, documents and Company
records are not there until they are added there.

## Updating

| Change | Command |
| --- | --- |
| Code | `./scripts/modal/redeploy.sh` |
| Settings in `.env.production` | `./scripts/modal/env-sync.sh`, which rewrites the secret from the file and redeploys |

`env-sync.sh` replaces the whole secret, so a key removed from the file is removed from the
deployment; keep `JWT_VERIFICATION_KEY`, `AGENTOS_URL`, `MCP_CONNECT_SECRET` and `DB_*` in
it. Keep the database: every conversation, agent built in Studio and Company record is in it.
An Agno upgrade may need a database migration after the deploy; see "Upgrading Agno" in
[AGENTS.md](../../../AGENTS.md#upgrading-agno).

Sandboxes for coding agents on the deployed platform are in
[docs/coding-agents.md](../../../docs/coding-agents.md), and more than one API instance in
[docs/scaling.md](../../../docs/scaling.md).
