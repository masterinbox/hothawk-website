# Repository agent instructions

## Standing rule: No Railway AI agents or automations

- Never use Railway's AI agent, Railway Agent, cloud agent tasks, or Railway automations through the Railway MCP server, Railway CLI, Railway API, or any other interface. Prohibited tools include `railway-agent`, `run-cloud-agent-task`, `create-automation`, `run-automation`, and related agent or automation tools. Railway bills its LLM usage separately to the repository owner's account.
- Do all coding, debugging, and investigation yourself. Use your own sub-agents for parallel work when appropriate and authorized, never Railway's agents.
- Use Railway only for direct operations: deploys, logs, variables, domains, and service configuration.
- If a task appears to require Railway's agent, stop and ask the repository owner for explicit permission before proceeding.
- This is a permanent instruction for every session and every repository belonging to the owner. Preserve it in `~/.codex/AGENTS.md` and the root `AGENTS.md` of each repository you work in.
