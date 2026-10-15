# Searcherries for Grok Build

Connect Grok Build to your AI visibility and SEO data, with GEO workflows that turn it into page changes.

[Searcherries](https://searcherries.com) tracks how AI assistants answer the questions your customers ask, which brands and sources those answers name, and what your Google Search Console, Bing Webmaster Tools and GA4 AI-traffic data says. This plugin connects Grok Build to that data through the hosted Searcherries MCP server and adds eight skills for GEO work: audits, content gaps, competitor comparisons, page briefs, question reviews, weekly reports and a prioritized action plan. Because Grok Build works in your repository, a workflow can end with edits to your website's code, shown to you before they are applied.

## Install

From the xAI marketplace, inside a Grok Build session:

```text
/marketplace
```

Select **Searcherries** and install it. Or from the terminal:

```bash
grok plugin install searcherries --trust
```

Directly from this repository:

```bash
grok plugin install eduardmur/searcherries-grok-plugin --trust
```

Start a new session after installing. The first Searcherries tool call opens your browser so you can sign in to Searcherries and authorize access; there is no API key to configure.

## Requirements

A Searcherries account on a paid plan (an active trial counts) with at least one project. [Start here](https://app.searcherries.com/register).

## Tools

The MCP server at `https://app.searcherries.com/mcp/searcherries` provides nine read-only tools:

| Tool | What it returns |
|------|-----------------|
| `get-action-plan` | Prioritized next steps for a project with dated evidence, an owner and a success measure; accepts a brand name or domain |
| `list-projects` | Your projects with status, tracked AI platforms, connected sources and the latest check date |
| `get-project-summary` | One compact snapshot: profile, questions, visibility KPIs, answer insights, top competitors and cited domains, 30-day search and AI-traffic totals, connection health |
| `get-ai-answers` | Stored AI answers per question and platform, with prominence level, sentiment, drawbacks, on-topic flag and cited URLs |
| `get-search-performance` | Google Search Console or Bing Webmaster Tools data: summary, top queries, pages, countries, opportunities, trends, question-shaped queries, daily series, history |
| `get-competitors` | Competitor ranking for the period, detail for one brand, or month-by-month history |
| `get-citations` | The URLs and domains AI answers cite, filterable by platform, question or your own site |
| `get-ai-traffic` | GA4 traffic from AI sources: summary, sources, landing pages, daily series, history |
| `get-project-data` | Several datasets in one call, or the full compact overview of a project |

Every response states the period it was measured in. Full reference: [searcherries.com/docs/mcp/tools](https://searcherries.com/docs/mcp/tools).

## Skills

| Skill | What it does |
|-------|--------------|
| `action-plan` | Your next five priorities with dated evidence, an owner and a success measure |
| `geo-audit` | Visibility score and change, where the brand is invisible, who wins, which sources shape the answers, five actions |
| `content-gaps` | Pages to publish or update, with the search demand that proves each one is worth it |
| `competitor-gap` | One competitor: the questions it wins, what it is praised for, the pages that make it visible, a counter-content plan |
| `page-brief` | A brief for one page: the queries and AI questions it should answer, the sources it competes with, the sections and facts it needs |
| `question-review` | Which tracked customer questions to keep, rephrase, retire or add |
| `weekly-report` | A one-page status with deltas, trends, competitor movement and three actions for next week |
| `improve-ai-visibility` | Applied when you ask why AI assistants leave your brand out or what to change on your site: gaps, competitors, citations, search demand, then page changes |

Every skill reads data through the MCP server only. Nothing in this plugin runs scripts, installs hooks, stores data or sends data anywhere other than the Searcherries server you sign in to.

## Example prompts

```text
What should I work on next to get recommended more often by AI assistants?
```

```text
Run a GEO audit of my project for the last 90 days.
```

```text
Why is Acme recommended instead of us, and how do we catch up?
```

```text
Which of our pages should we update first? Show the evidence, then propose the changes.
```

```text
Write a brief for /pricing based on our search queries and the AI questions it should answer.
```

## Authentication, data and permissions

- The plugin connects only to `https://app.searcherries.com/mcp/searcherries`.
- Authentication uses the Searcherries OAuth flow in your browser. The plugin does not read local credentials, secrets, `.env` files or environment variables.
- The server is read-only: it cannot change projects, questions or billing, and it only sees the projects of the account you authorize.
- Data returned by Searcherries is processed in your Grok Build session and is subject to the [Searcherries privacy policy](https://searcherries.com/privacy) and [terms](https://searcherries.com/terms).

## Resources

- [MCP overview](https://searcherries.com/docs/mcp/overview)
- [Tool reference](https://searcherries.com/docs/mcp/tools)
- [Support](https://searcherries.com/docs/account/support)
- [Report a plugin issue](https://github.com/eduardmur/searcherries-grok-plugin/issues)

## License

MIT. See [LICENSE](LICENSE).
