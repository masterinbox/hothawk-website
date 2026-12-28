# Repository agent instructions

## Standing rule: No Railway AI agents or automations

- Never use Railway's AI agent, Railway Agent, cloud agent tasks, or Railway automations through the Railway MCP server, Railway CLI, Railway API, or any other interface. Prohibited tools include `railway-agent`, `run-cloud-agent-task`, `create-automation`, `run-automation`, and related agent or automation tools. Railway bills its LLM usage separately to the repository owner's account.
- Do all coding, debugging, and investigation yourself. Use your own sub-agents for parallel work when appropriate and authorized, never Railway's agents.
- Use Railway only for direct operations: deploys, logs, variables, domains, and service configuration.
- If a task appears to require Railway's agent, stop and ask the repository owner for explicit permission before proceeding.
- This is a permanent instruction for every session and every repository belonging to the owner. Preserve it in `~/.codex/AGENTS.md` and the root `AGENTS.md` of each repository you work in.

<!-- no-railway-agent-rule -->
## Railway: never use Railway's AI agent

Never use Railway's AI agent for work on this project. That means no Railway Agent, no cloud agent tasks and no Railway automations, whether through the Railway MCP server (for example `railway-agent`, `run-cloud-agent-task`, `create-automation`, `run-automation`), the Railway CLI or the API. Railway bills that LLM usage to the owner's Railway account, on top of the AI plans already paid for.

Do all coding, debugging and investigation yourself, with your own sub-agents if you need parallel work. Use Railway only for direct operations: deploys, logs, variables, domains and service config.

If a task seems to need Railway's agent, stop and ask the owner first.
