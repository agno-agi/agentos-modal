---
name: deploy-platform
description: Deploy this AgentOS to Modal with Neon PostgreSQL through its scripts, configure the public URL for scheduling and MCP sign-in, and check the live platform. Use when the person wants the platform live or in production, wants to redeploy or update what is deployed, or wants a production setting or credential changed.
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

Never print credentials. The JWT verification key is public.

## 1. Tools and settings

Use the GitHub `OWNER/REPO` the person specified. If it’s unclear, ask “Which GitHub
`OWNER/REPO` should I use?” Wait for their answer before creating the repository or pushing.

Use a private repository unless they want it public. If `origin` points to the template, rename it to `upstream` and set
`origin` to their repository.

For the first push, confirm `git ls-remote origin` succeeds and returns no refs. Review
`git status` and commit the files the person wants to deploy. Keep `.env` and credentials
out of Git. Follow [Make this codebase yours](../../../README.md#make-this-codebase-yours)
to keep the original branch locally and create a fresh `main` with the same files.
Skip the branch rename if there is no local `main`. On a retry, reuse the initial
commit you already prepared. Verify `git rev-list --count main` returns `1`, then
run `git push -u origin main`.

If the remote already has commits, use its existing deployment branch and history.
Never force-push during deployment.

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
in [docs/agentcore.md](../../../docs/agentcore.md) are in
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
(`https://<workspace>--agentos.modal.run`), then pauses for
the JWT verification key and deploys again with every key in the env file.

## 3. Sign-in

Use the URL shown by `up.sh`.

In [AgentOS](https://os.agno.com/?ref=modal-template), the person creates a **Live**
connection with the public URL, enables JWT authorization for it (when connecting, or later
from the OS Settings page) and copies the public verification key.

Paste the key at the prompt. Without a terminal, save the whole PEM as a quoted
multi-line `JWT_VERIFICATION_KEY` in `.env.production` and run `./scripts/modal/env-sync.sh`.
With `prd` and no key the API refuses to start.

Check that `AGENTOS_URL` is the Modal app’s public HTTPS URL without a trailing slash.
The scheduler and MCP sign-in use this URL.

To connect Claude or ChatGPT, add `<AGENTOS_URL>/mcp` in the client, sign in with Agno
and approve the connection. Use the same public origin registered in the AgentOS UI.
Coding clients can use `uvx agno connect --url <AGENTOS_URL>`. People who previously
connected with a shared secret will need to reconnect and sign in.

## 4. Check it

A finished `modal deploy` is not a working deployment. Read `modal app logs agentos`, then:

- `/health` answers and `/docs` loads.
- `/agents` with no token is refused.
- The AgentOS UI connects and Super Agent answers the person. New users get the `platform`
  role by default and can use Super Agent. Before onboarding external users, set
  `default_role` to `member` in [app/auth.py](../../../app/auth.py) and redeploy.
  Grant `platform` access as needed in the AgentOS UI or through the `/authz` API.
- With MCP set up: a POST to `/mcp` with no token is refused and the person's client
  connects. A plain `GET /mcp` shows nothing either way.

Production has its own database. Agents built by Super Agent locally, documents and CompanyOS
records are not there until they are added there.

See [Deploy to Modal](../../../README.md#deploy-to-modal) for the production role setup.

## Updating

| Change | Command |
| --- | --- |
| Code | `./scripts/modal/redeploy.sh` |
| Settings in `.env.production` | `./scripts/modal/env-sync.sh`, which rewrites the secret from the file and redeploys |

`env-sync.sh` replaces the whole secret, so a key removed from the file is removed from the
deployment; keep `JWT_VERIFICATION_KEY`, `AGENTOS_URL` and `DB_*` in
it. Keep the database: every conversation, agent built in Studio and CompanyOS record is in it.
An Agno upgrade may need a database migration after the deploy; see "Upgrading Agno" in
[AGENTS.md](../../../AGENTS.md#upgrading-agno).

To enable hosted coding agents, follow [setup-coding-agents](../setup-coding-agents/SKILL.md).
See [docs/coding-agents.md](../../../docs/coding-agents.md) for sandbox configuration.
See [docs/scaling.md](../../../docs/scaling.md) before adding API replicas.
