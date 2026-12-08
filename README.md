# AgentOS: The Agent Platform for Your Company

AgentOS gives your company one place to build, run, and manage its agents. Automate day-to-day work with custom agents and workflows, and build agents that serve your customers. AgentOS is open source, runs in your cloud, and gives you complete control of your data.

## What's included

- **Super Agent.** The agent your team talks to about the platform. Ask it to build an agent, run one you already have, create a Project, or give the right agent a Task.
- **CompanyOS.** Give your agents a Goal to work toward. For example, the included AgentOS maintenance Goal checks the upstream template every Monday. When it finds a newer Agno version, it proposes an upgrade Task for your team to review.
- **Custom agents, teams, and workflows** for your team and your customers. Create them in Studio, write them in Python, or ask Super Agent to build them for you. Try asking it to build Dot, an agent that turns what your team shares into notes and connects related ideas over time.
- **Coding agents.** Add Claude Code and Codex to your agent platform with `/setup-coding-agents`. Give them work in the AgentOS UI, through Super Agent, or from an MCP client.

Use the [AgentOS UI](https://os.agno.com/?ref=modal-template) to chat with agents, inspect runs and traces, and track their work. This template runs locally with Docker and deploys to Modal (+ Neon Postgres).

> [!TIP]
> Connect your Claude, ChatGPT, Claude Code or Codex to your AgentOS over MCP. Use your favorite MCP client to build and run swarms of agents.

## Get started

Give this prompt to your coding agent:

```text
Help me set up my agent platform.

Clone https://github.com/agno-agi/agentos-modal into a folder called agent-platform,
cd into it, and follow .agents/skills/setup-platform/SKILL.md.
```

It checks Docker is running, helps you configure your API key, starts the platform and tests Super Agent. If you've already cloned the repo, run the `/setup-platform` skill.

### Or run it yourself

You'll need Git, Docker, and an OpenAI API key.

```sh
git clone https://github.com/agno-agi/agentos-modal agent-platform
cd agent-platform
cp example.env .env
```

Set `OPENAI_API_KEY` in `.env`, then start the platform:

```sh
docker compose up -d --build
```

Once [localhost:8000/docs](http://localhost:8000/docs) loads:

1. Sign in at [os.agno.com](https://os.agno.com/?ref=modal-template).
2. Choose **Connect OS**, select a local connection, and enter `http://localhost:8000`.
3. Open **Super Agent** and choose "Help me set my first Goal. Ask me what I want to achieve."

## Deploy to Modal

Ask the coding agent on your computer to follow
[/deploy-platform](.agents/skills/deploy-platform/SKILL.md), or use the steps below.

You'll need the Modal CLI with `modal token new` completed, the Neon CLI with
`neonctl auth` completed, Python 3 and OpenSSL.

### 1. Set your production settings

```sh
[ -f .env.production ] || cp example.env .env.production
```

Add `OPENAI_API_KEY` and whatever your agents need, such as `CLAUDE_1_OAUTH_TOKEN` or
`ANTHROPIC_API_KEY` for `claude-1`. Keep `RUNTIME_ENV=prd` or leave it unset. The scripts
read `.env.production` before `.env` and upload every key in the file to the
`agentos-secrets` Modal secret.

Set `NEON_ORG_ID` in `.env.production` (find it with `neonctl orgs list`). To use an
existing database, fill in the `DB_*` settings instead. An existing database is not
deleted by the teardown script unless its `NEON_PROJECT_ID` is recorded.

With a coding agent on and `SANDBOX_ENABLED = True` in `app/sandbox.py`, set up the
[AgentCore sandbox](docs/agentcore.md) first and add its
settings to `.env.production`: the Modal image selects `SANDBOX_PROVIDER=agentcore`, and
the API does not start without them.

### 2. Deploy and turn sign-in on

```sh
./scripts/modal/up.sh
```

This creates a Neon PostgreSQL database and the Modal secret, then deploys
[modal_app.py](modal_app.py): the image is built from this checkout and runs in one
always-warm container. These are billed resources. When the script shows the public URL
and asks for a verification key:

1. Open [os.agno.com](https://os.agno.com/?ref=modal-template), choose **Connect OS**, and select **Live**.
2. Enter the public URL and enable JWT authorization.
3. Copy the full public verification key into the script's prompt.

The script saves the key and connection settings in `.env.production`. If you skipped the
prompt, save the quoted `JWT_VERIFICATION_KEY` there and run
`./scripts/modal/env-sync.sh` to finish. Production does not start without the key.

### 3. Check the deployment

Open `/health` and `/docs` on your public URL, then connect through the AgentOS UI. Verify
that `/agents` rejects requests without a token. `modal app logs agentos` shows the
startup logs.

New users get the `platform` role by default and can run Super Agent, use Company and build
components. Before onboarding external users, set `default_role` to `member` in
[app/auth.py](app/auth.py) and redeploy. Grant `platform` access as needed in the AgentOS UI
or through the `/authz` API. Slack follows the same roles:
a sender without the `platform` role gets a private reply and no answer from Super Agent.

Production has its own database, so add your agents' documents there too. See
[example.env](example.env) for the other settings, including Slack credentials,
and [scaling](docs/scaling.md) before adding API replicas.

### Update or remove the deployment

| What you want to do | Command |
| --- | --- |
| Deploy code changes | `./scripts/modal/redeploy.sh` |
| Upload production settings and redeploy | `./scripts/modal/env-sync.sh` |
| Remove the deployment | `./scripts/modal/down.sh` |

`down.sh` removes the Modal app and its secret, and deletes the Neon project, with all
its data, when `NEON_PROJECT_ID` is recorded. Review the resources it lists before
confirming.

## Connect Slack

Follow the [Slack interface setup](https://docs.agno.com/agent-platform/connect-slack). Set `SLACK_BOT_TOKEN`, `SLACK_SIGNING_SECRET` and `AGENTOS_PROACTIVE_CHANNEL`.

## Skills

This codebase comes with skills that teach your coding agent how to work on your platform, from setting it up to deploying it. Ask it to run the skill you need:

| When you want to | Run the skill |
| --- | --- |
| Set up the platform | [/setup-platform](.agents/skills/setup-platform/SKILL.md) |
| Turn on coding agents | [/setup-coding-agents](.agents/skills/setup-coding-agents/SKILL.md) |
| Build a new agent | [/create-agent](.agents/skills/create-agent/SKILL.md) |
| Change an agent: new tools, new behavior or a bug fix | [/extend-agent](.agents/skills/extend-agent/SKILL.md) |
| Write evals to test an agent | [/create-evals](.agents/skills/create-evals/SKILL.md) |
| Find out why an agent falls short and fix it | [/improve](.agents/skills/improve/SKILL.md) |
| Deploy to Modal (+ Neon Postgres) | [/deploy-platform](.agents/skills/deploy-platform/SKILL.md) |

## Local development

Install [uv](https://docs.astral.sh/uv/), then create and activate a virtual environment
from the repository root.

```sh
./scripts/setup_venv.sh
source .venv/bin/activate
```

After making changes, check formatting, lint, and types:

```sh
./scripts/format.sh
./scripts/validate.sh
```

With PostgreSQL running, test Super Agent with evals:

```sh
python -m evals --tag smoke
```

## Make this codebase yours

Create an empty private repository on GitHub and use the commands below to commit and
push your changes. Your new repository will start with one commit containing those files.

```sh
git remote rename origin upstream
git remote add origin https://github.com/YOUR-ORG/YOUR-REPO.git
git branch -m main template-main
git checkout --orphan main HEAD
# Use git add <path> for any new or modified files you want to include.
git commit -m "Initialize agent platform"
test "$(git rev-list --count main)" = 1 && git push -u origin main
```

## Learn more

- [Build your first agent](https://docs.agno.com/agent-platform/first-agent)
- [Run coding agents](docs/coding-agents.md)
- [Organize work with CompanyOS](https://docs.agno.com/agent-platform/company-os)
- [Deploy to Modal (+ Neon Postgres)](.agents/skills/deploy-platform/SKILL.md)
- [Scale the platform](https://docs.agno.com/agent-platform/scaling)
