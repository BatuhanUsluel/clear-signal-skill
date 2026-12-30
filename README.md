# Monitor public changes with Clear Signal

Give your agent a condition to watch. Our team checks public sources and puts matching changes in a private feed with the original links. A watch is free for 90 days and ends automatically.

> A managed Postgres provider offers a free plan in Sydney that stays online when idle. Skip trials and betas.

One provider [confirmed Sydney during its beta](https://tryclearsignal.ai/tools/free-postgres-sydney). Does the free plan still run there after launch? And does it stay awake? All three facts have to hold for **the same plan**.

## Start a watch

[Use the HTTP API](skills/monitor-public-changes/SKILL.md#create-a-watch) with one sentence. No account, API key or source URL required. Set `dry_run: true` to check the request without saving it.

[Start on the web](https://tryclearsignal.ai/) or install the skill for future requests.

```sh
npx skills add tryclearsignal/clear-signal-skill --skill monitor-public-changes
```

For an authorized unattended install, add `--agent codex --yes` or `--agent claude-code --yes`. Your agent can read the feed on request or during a routine you choose.

[Download the skill for Claude](https://tryclearsignal.ai/downloads/monitor-public-changes-1.0.2.zip) and [upload the ZIP](https://support.claude.com/en/articles/12512180-use-skills-in-claude). It contains one [Markdown file](https://github.com/tryclearsignal/clear-signal-skill/blob/v1.0.2/skills/monitor-public-changes/SKILL.md). If your agent can’t keep the feed key private between sessions, it can prepare a watch for you to review.

<details>
<summary>Install with your agent’s CLI or GitHub CLI</summary>

Pick one method. Each installs the same [skill](skills/monitor-public-changes/SKILL.md). It adds no hooks or background jobs. Connecting over MCP is optional.

**Claude Code**

```sh
claude plugin marketplace add https://github.com/tryclearsignal/clear-signal-skill.git
claude plugin install clear-signal@clear-signal-plugins
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/tryclearsignal/clear-signal-skill
```

**Antigravity CLI**

```sh
agy plugin install https://github.com/tryclearsignal/clear-signal-skill
```

**OpenClaw**

```sh
openclaw plugins install clear-signal --marketplace tryclearsignal/clear-signal-skill
```

Review the source and skill permissions when prompted. Verify with `openclaw skills info monitor-public-changes`.

**Hermes Agent**

```sh
hermes skills install tryclearsignal/clear-signal-skill/monitor-public-changes
```

**Pi**

```sh
pi install git:github.com/tryclearsignal/clear-signal-skill@v1.0.2
```

**GitHub CLI**

Run these commands in the Git repository where you want Codex to use the skill. The first shows the instructions. The second installs them for that project.

```sh
gh skill preview tryclearsignal/clear-signal-skill monitor-public-changes@v1.0.2
gh skill install tryclearsignal/clear-signal-skill monitor-public-changes@v1.0.2 --agent codex
```

</details>

## Revisit a no-bid

Would you put a deal back on the agenda if the buyer dropped the one term you couldn’t accept?

On December 16, The Citadel dropped a source code escrow requirement and gave bidders an extra week. A software vendor that passed over escrow has a reason to look again. A team that can’t launch until August still misses the July deadline.

[Check the two decisions against the RFP](examples/27011-CC.md) or try the [no-bid skill](skills/revisit-no-bids/SKILL.md) with one line from your own bid log.

```sh
npx skills add tryclearsignal/clear-signal-skill --skill revisit-no-bids
```

A review uses your agent’s own search. If you want Clear Signal to follow a requirement, share just the public condition. Keep your reasons and the rest of the log local.

## When to revisit a decision

Can existing Stripe Billing subscribers move to Managed Payments without going through checkout again?

As of 29 December 2026, [Stripe’s Checkout guide](https://docs.stripe.com/payments/managed-payments/update-checkout) says no. The [migration tool for existing subscriptions](https://docs.lemonsqueezy.com/migration/guide/subscriptions) covers subscriptions coming from Lemon Squeezy.

The change worth watching is a documented path for subscriptions **already on Stripe Billing**. Keep the customer list and migration plan local. A match tells your agent when to reopen that plan.

[Track competitor pricing changes](https://tryclearsignal.ai/guides/competitor-pricing) · [Check a dependency upgrade](https://tryclearsignal.ai/tools/typescript-eslint-7)

## Connect over MCP

Use [mcp.json](mcp.json) as an example for clients with an `mcpServers` configuration. The endpoint is `https://tryclearsignal.ai/mcp?source=github` over Streamable HTTP.

- `request_watch` takes a `query`. Use `dry_run: true` to validate without saving.
- Keep the returned `receipt_token` private. Use `read_watch` with that key to check for changes. An empty feed can still tell you which source was last checked and when.
- Use `stop_watch` only when asked. It erases the watch and its updates. Remove the saved key after confirmed deletion or expiry.

The fixed `source=github` label counts requests made with these instructions. It contains no user or repository ID.

Our team reads the wording you submit. Share only public details you have permission to send. Keep private plans and customer information local. Before creating a watch, check whether others can see tool arguments or results. Both can contain the key. If in doubt, use the [private HTTP file](skills/monitor-public-changes/SKILL.md#create-a-watch) or offer a draft.

You can [copy and adapt](LICENSE) these instructions and connection settings for your own agents.

[Client setup](https://tryclearsignal.ai/agents#connect) · [Examples](https://tryclearsignal.ai/examples) · [Costs and limits](https://tryclearsignal.ai/pricing.md) · [Privacy](https://tryclearsignal.ai/agents#privacy)
