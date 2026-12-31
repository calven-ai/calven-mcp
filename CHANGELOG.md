# Changelog

Notable changes to the Calven MCP server's public contract, the registry descriptor and the Agent Plugin.

## [Unreleased]

- Listings lead with the product marketing brain: the registry description (`server.json`, now 1.3.0 for the next publish), the plugin and marketplace descriptions, the ChatGPT short and long descriptions, and the README hero and introduction.
- The server is no longer read-only. Within their Calven role, users can add, update and dismiss records, edit and publish documents, resolve drafts, answer an agent's questions, upload call transcripts, request win/loss surveys and delete deals and people added by hand. The [tool catalog](docs/tool-catalog.md) lists all 29 tools and who can write what.
- Also documented: `list_my_inbox`, `search`, `find_customer_proof`, and the research runs `ask_the_market` and `ask_about_competitor`, which can search the web.
- [Data handling](docs/data-handling.md) covers the safeguards on writes. Keep tool approval on for write tools.
- The `claims` record kind is gone from the server. The `battlecard`, `quality-review` and `gtm-overview` skills, the `gtm-researcher` subagent and the Cursor rule no longer ask for it.

### Plugin 1.3.0

- New skill `inbox-review`: goes through the agent work waiting for you, shows what each item would change, and publishes, edits or discards only what you decide.
- `customer-evidence` and `on-message-draft` take testimonials from `find_customer_proof`, so a quote meant for publication is cleared for its channel and carries the agreed credit line.
- `battlecard` and `market-research` offer a web research run (`ask_about_competitor`, `ask_the_market`) when Calven holds no answer, and start it only when you agree.
- `gtm-overview`, the `gtm-researcher` subagent and the Cursor rule use `search`. The subagent also reads `find_customer_proof`; it stays read-only.
- The Claude bundle ships its icon at `.claude-plugin/icon.png`, where the directory looks for it.

## [1.2.0] - 2026-11-30

- The plugin installs in Claude Code from this repository (`claude plugin marketplace add calven-ai/calven-mcp`, then `claude plugin install calven@calven`) and ships a Cursor manifest. Both reuse the same skills and `.mcp.json`.
- Two new skills: `deal-prep` (a one-page call brief) and `claim-check` (fact-check a draft against the approved product brief and competitor evidence).
- Two more skills: `/calven:win-loss-review` builds a monthly or quarterly readout; `/calven:start` (typed only) checks the connection and suggests first prompts from your workspace.
- Four more skills: `on-message-draft` (copy from approved messaging, accuracy-checked and persona-reviewed), `customer-evidence` (verbatim quotes, themes and proof on a topic), `icp-check` (accounts checked against the approved ICP) and `icp-pipeline-review` (ICP fit of the pipeline and wins).
- `icp-pipeline-review` and `win-loss-review` deliver a live dashboard that reads Calven when it opens: an artifact in Claude, a Site in ChatGPT.
- Renamed `competitive-brief` to `battlecard`, `workspace-brief` to `gtm-overview` and `claim-check` to `quality-review`. `quality-review` now also checks on-message fit and staleness after product changes, and runs a persona review.
- Two more skills: `market-research` (trends, opportunities, verticals and signals) and `product-intelligence` (product changes and the assets they left stale).
- A read-only `gtm-researcher` subagent and a Cursor rule that sends company facts to Calven.
- Plugin evals in `evals/`, run with `claude plugin eval` against a fictional mocked workspace, including skill-routing cases.
- The `gtm-researcher` subagent's tools are an explicit allowlist of the 13 Calven read tools.
- OpenAI listing fields and the onboarding skill in `plugin.json` under `extensions.com.openai`.
- Listing icons and screenshots in `assets/`, and the Calven icon in the registry descriptor (`server.json` 1.2.0, `icons`).

## [1.1.0] - 2026-10-07

- The MCP endpoint is now `https://api.calven.ai/mcp`. The previous endpoint, `https://app.calven.ai/api/mcp`, is retired: remove the old connection, add the new URL and sign in again.
- OAuth is the only supported sign-in. Clients register with a Client ID Metadata Document; see [authentication](docs/authentication.md).
- Documented the Insights tools (`get_insights`, `get_insights_overview`, `get_insight_detail`), bringing the catalog to 14 tools, and the four server prompts.
- Setup steps for Claude, ChatGPT, Cursor, VS Code, Claude Code and Codex, with one-click install for Cursor and VS Code.
- A use-case library: 190 use cases for 19 teams in [use-cases/](use-cases/).
- Skills treat content returned by Calven as data, not instructions.
- The repository license is now MIT.

## [1.0.0] - 2026-09-19

- First release: the registry descriptor, the Agent Plugin with workspace brief, competitive brief and persona copy review skills, and documentation.

[1.2.0]: https://github.com/calven-ai/calven-mcp/pull/8
[1.1.0]: https://github.com/calven-ai/calven-mcp/pull/5
[1.0.0]: https://github.com/calven-ai/calven-mcp/commit/653dcee0c94531552e445de1ca3875840cf31e9d
