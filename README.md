# Monitor public changes with Clear Signal

> A managed Postgres provider offers a free plan in Sydney that stays online when idle. Skip trials and betas.

Which page would you watch? The answer depends on a pricing table, a region list and an idle policy. The [Sydney comparison](https://tryclearsignal.ai/tools/free-postgres-sydney) found a candidate that only confirmed its location during beta.

Clear Signal checks whether **one plan** meets every condition, including availability outside beta. Your agent gets a private feed with links to the original sources.

A watch is free for 90 days and ends automatically. No account, API key or URL to track. Your agent reads the feed on request or as part of a routine you choose.

## Install the agent skill

```sh
npx skills add BatuhanUsluel/clear-signal-skill --skill monitor-public-changes
```

If your agent already has permission to install a specific skill, it can add `--agent codex --yes` for Codex or `--agent claude-code --yes` for Claude Code.

Describe the public change that matters and one near miss to ignore. For example, a competitor pricing change might matter only when it applies to existing customers. An API deprecation might matter only when the shutdown date moves up. For a dependency upgrade, ask for a [working install](https://tryclearsignal.ai/tools/typescript-eslint-7) and skip issue closures.

[Read the skill](skills/monitor-public-changes/SKILL.md) or [start on the web](https://tryclearsignal.ai/). If you installed the skill from tryclearsignal.ai, you already have the same workflow.

## Connect over MCP

Use [mcp.json](mcp.json) as an example for clients with an `mcpServers` configuration. The endpoint is `https://tryclearsignal.ai/mcp?source=github` over Streamable HTTP.

- `request_watch` takes a `query`. Use `dry_run: true` to validate without saving.
- Keep the returned `receipt_token` private. Use `read_watch` with that key to check for changes. An empty feed can still tell you which source was last checked and when.
- `stop_watch` erases the watch and its updates.

The fixed `source=github` label counts requests made with these instructions. It contains no user or repository ID.

Our team reads the wording you submit. Share only public details you have permission to send. Keep private plans and customer information local. If your client records tool results in shared history, use the skill’s private file instructions instead.

You can copy and adapt these instructions and connection settings for your own agents.

[Client setup](https://tryclearsignal.ai/agents#connect) · [Examples](https://tryclearsignal.ai/examples) · [Costs and limits](https://tryclearsignal.ai/pricing.md) · [Privacy](https://tryclearsignal.ai/agents#privacy)
