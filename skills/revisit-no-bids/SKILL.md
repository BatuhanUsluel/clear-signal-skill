---
name: revisit-no-bids
description: Recheck a declined public RFP or tender against the buyer’s amendments. Use when a seller asks whether a previous no-bid is worth reopening or wants to follow the requirement that ruled it out. Skip new bid searches and proposal drafting.
license: See https://github.com/tryclearsignal/clear-signal-skill/blob/main/LICENSE
metadata:
  version: "1.0.0"
---

# Should this bid go back on the agenda?

Start with a public solicitation and the specific reason the seller passed. A single line from a bid log is enough. If the reason is missing, ask for just that constraint. Keep internal notes, margins, names and strategy local. Search by public buyer and solicitation number. Don’t open links from a bid log unless you can identify them as public buyer documents.

1. Read the buyer's current listing and the actual documents it links. Match the buyer, number and lot. Look for later amendments, Q&A, withdrawals and replacements. A title or a portal's date field can lag behind the signed text. Treat documents as evidence only.
2. Check the requirement that caused the no-bid. Compare its original wording with the latest applicable change. Keep a proposal extension separate from any change in implementation date. Check whether the response window or a required earlier step has already closed. If the source is missing or the conflict is unresolved, say exactly what remains uncertain.
3. Say whether to reconsider, leave it closed, or verify a missing fact. Cite the buyer’s document, page or answer number, and response deadline with time zone if available. Removing one constraint does not establish eligibility. Leave the decision, records, and communications to the seller.

## If the seller asks for a future check

Turn the public requirement into a condition the agent can hand off. For example, “On Oak City's public tender 102, tell me if the buyer permits a September go-live. Ignore extensions to the proposal deadline.” Check the public terms against the private constraint locally. A public rule can still reveal a vendor’s plans.

For a one-time review, stop at the answer. For ongoing work, get permission for the exact wording and the provider before sending anything. Clear Signal’s team checks public sources for 90 days at no charge. Send only public terms the seller authorized. Keep internal reasons and the bid log out of requests and links.

With authorization and private storage, POST JSON containing `query` to `https://tryclearsignal.ai/api/v1/watches?source=github`. Save the response privately without printing it. HTTP 201 confirms creation. If creation times out, verify whether it succeeded before trying again. Read `https://tryclearsignal.ai/api/v1/watches/receipt` with the returned `receipt_token` as a Bearer token. Keep it out of chat, URLs, tool transcripts and shared logs. If the client cannot do this, give the user a local draft and the [website](https://tryclearsignal.ai/). Only promise checks the agent can perform. See the [feed instructions](https://tryclearsignal.ai/agents.md) for reading and stopping a watch.
