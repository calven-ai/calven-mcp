# Tool catalog

Calven exposes 29 tools: 16 read tools, three that start an agent run, and ten that write to the workspace. Results and permissions follow the connected user's Calven role and product scope.

| Tool | Behavior | Mode | Annotations |
| --- | --- | --- | --- |
| `get_workspace_overview` | Shows the workspace, products, available strategy documents, record counts, and links to Calven app pages. | Read | read-only |
| `list_products` | Lists products used to scope later requests. | Read | read-only |
| `search` | Keyword search across every record kind and published document. | Read | read-only |
| `get_strategy_document` | Reads positioning, messaging, ICP, or the product brief, company-wide or per product. | Read | read-only |
| `list_documents` | Finds published documents available to the user. | Read | read-only |
| `read_document` | Reads one document by its returned identifier: the published version, or the draft waiting for review. | Read | read-only |
| `list_records` | Searches and filters a supported record kind, and lists the cells a write to that kind takes. | Read | read-only |
| `get_record` | Reads one record by identifier or, where supported, exact name. | Read | read-only |
| `get_competitor` | Reads one competitor: its battlecard material, recent signals and the outline of its deep-dive dossier. The full dossier is read with `read_document`. | Read | read-only |
| `get_persona` | Reads a named buyer, stakeholder, or user persona. | Read | read-only |
| `find_customer_proof` | Finds customer testimonials cleared for one channel, such as sales or website, each with the credit line the customer agreed to. | Read | read-only |
| `get_insights` | Reads one Insights dashboard as data: KPIs with their change against the prior period, breakdowns, rankings, trends. | Read | read-only |
| `get_insights_overview` | Reads every dashboard's headline KPIs, the biggest movers, top loss reasons, product gaps, and data availability. | Read | read-only |
| `get_insight_detail` | Reads the rows behind one dashboard number: deals in a bucket, deals against a competitor, survey answers, a competitor's ads or open roles, one AI answer. | Read | read-only |
| `review_against_personas` | Starts an asynchronous review of supplied copy against selected personas. | Agent run | not read-only, non-destructive |
| `ask_the_market` | Starts a research run that answers one market question, from stored evidence first and the web for gaps, with citations. | Agent run | not read-only, non-destructive |
| `ask_about_competitor` | Starts a research run that answers one question about a competitor, from stored evidence first and the web for gaps, with citations. | Agent run | not read-only, non-destructive |
| `get_task` | Polls an asynchronous task and returns its status or result. | Read | read-only |
| `create_records` | Adds up to 25 records of one kind. A new competitor or persona is researched by its agent and counts against the plan. | Write | not read-only, non-destructive |
| `update_records` | Changes cells of up to 25 records, including approving one. A record someone changed since it was read is left as it is and reported as a conflict. | Write | destructive |
| `dismiss_records` | Takes up to 25 records out of the curated view without deleting them. The reply carries the call that puts them back. | Write | destructive |
| `delete_records` | Deletes deals and people added by hand, in a workspace with no CRM connected. No other kind can be deleted. | Write | destructive, not idempotent |
| `update_document` | Replaces whole sections of a published document and publishes the next version. Other sections stay as they are. | Write | destructive |
| `update_document_draft` | Replaces whole sections of the draft waiting for review, without publishing it. | Write | destructive |
| `resolve_document_draft` | Publishes or discards the draft waiting for review. | Write | destructive |
| `answer_questions` | Records the user's answers to an agent's questions about positioning, ICP or messaging, and can hand them to the agent, which prepares a draft for review. | Write | destructive |
| `upload_transcript` | Stores a customer or prospect call transcript and starts the Voice of Customer agent on it. | Write | not read-only, non-destructive |
| `request_win_loss_survey` | Files a win/loss survey for one buyer. A person reviews and sends it from the Calven inbox. | Write | not read-only, non-destructive |
| `list_my_inbox` | Lists the agent work waiting for the user's decision, each with the calls that read and resolve it. | Read | read-only |

Every tool sets a display `title`, declares an `outputSchema` and sets all four annotations:

| Tools | `readOnlyHint` | `destructiveHint` | `idempotentHint` | `openWorldHint` |
| --- | --- | --- | --- | --- |
| Read tools | `true` | `false` | `true` | `false` |
| Agent runs, `create_records`, `upload_transcript`, `request_win_loss_survey` | `false` | `false` | `true` | `false` |
| `update_records`, `dismiss_records`, `update_document`, `update_document_draft`, `resolve_document_draft`, `answer_questions` | `false` | `true` | `true` | `false` |
| `delete_records` only | `false` | `true` | `false` | `false` |

"Destructive" here means the call replaces or removes something a person can see, so clients that honor the hint ask before running it.

## Who can write

Write tools apply the same rules as the Calven app:

- **Records:** the manager of the agent that maintains them, a workspace admin, or an owner of a product the record is tagged with. Signal sources, and deals and people added by hand, take an agent manager or an admin.
- **Documents and drafts:** the manager of the agent that maintains the document, a workspace admin, or the owner of the product it belongs to.
- **An agent's questions:** the manager of that agent or a workspace admin.
- **Transcripts:** a workspace admin or the manager of any agent.
- **Win/loss surveys:** the manager of the Win/Loss agent or a workspace admin.

A refused call writes nothing and says who can make the change. Calven MCP sends no email, posts no message and never changes a record in a connected CRM.

## Prompts

The server also publishes four ready-made prompts, listed by clients that support MCP prompts (slash commands or a prompt picker): how do we compete with a competitor, what are a competitor's strengths, who our competitors are, and a monthly insights review.

## Record kinds

`list_records` and `get_record` cover:

- competitors and competitive signals;
- personas;
- trends, market opportunities, analyst findings, analyst recognitions, and raw market signals;
- customer conversations, themes, customer quotes, and vendor quotes;
- deal drivers, deal findings, monthly win/loss findings, surveyed deals, and survey responses;
- product changes and product drift findings;
- signal sources (the links Calven collects from);
- permitted CRM accounts, contacts, and deals.

What each kind takes through the write tools:

| Kind | Create | Update | Dismiss | Delete |
| --- | --- | --- | --- | --- |
| Competitors, personas | Yes | Yes | Yes | No |
| Customer quotes | Yes | Yes | Yes | No |
| Trends, market opportunities | No | Yes | Yes | No |
| Competitive signals, product drift findings, monthly win/loss findings | No | Approve or reject only | Yes | No |
| Product changes | No | Yes | Yes | No |
| Deal drivers | No | Yes | No | No |
| Signal sources | Yes | Yes | No | No |
| Deals added by hand | Yes | Yes | No | Yes |
| People added by hand | With their deal | Yes | No | Yes |
| Companies added by hand | With their deal | Yes | No | With their last deal |

Every other kind, and every record synced from a CRM, is read-only here.

## Insights dashboards

`get_insights`, `get_insights_overview`, and `get_insight_detail` cover win/loss, win/loss program health, competitive intelligence, voice of customer, ICP, persona, positioning, messaging, market research, and product intelligence. Every rate comes with its sample size and window.

The tool schema returned by `tools/list` is authoritative for current filters, required arguments, limits, and output structure.

## Evidence rules

- Treat an empty result or missing document as a gap in the workspace.
- Do not replace missing evidence with model memory.
- Distinguish a security-restricted field from missing data.
- Preserve source references returned by Calven.
- Dashboard numbers come from the Insights tools, never from adding up rows.
- Use the product name for scope when the user supplies one. Use returned identifiers only where the tool requires them.

## Public catalog changes

A tool change updates this catalog, the skills that use it and the validator in the same release.
