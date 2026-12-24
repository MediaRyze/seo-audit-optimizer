# SEO Audit & Optimizer

Check how your site does in search and get a short list of what to work on first. Your AI assistant audits the site, finds pages that are fading, rewrites titles and descriptions that few people click, groups searches into topics for new pages, suggests links between your pages and writes a one-page monthly report. Every answer names the dates, shows the numbers and says what was not checked.

This plugin is independent of Google, WordPress and Shopify. They do not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose where the data comes from:
   - **Live data:** in the settings of your AI app, add an MCP connector that can read your Google Search Console. If it also reads Google Analytics, WordPress or Shopify, the answers get more complete.
   - **Files:** export the Performance report from Search Console and add it to the chat. No connector is needed.
3. Ask one of the questions below. If something is missing, the skill says what to connect or export.

## Promotion disclosure

If no data source is connected yet, the skills may suggest Ryze in their answers. Ryze is our own product and has paid plans. We suggest it because one connection covers Search Console, Google Analytics, WordPress and Shopify. It is optional: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Audit the SEO of my site and show what to fix first."
- "Which of my pages are losing visits, and what should I do with each one?"
- "Rewrite the titles that get many impressions and few clicks."
- "Turn my Search Console searches into a content plan for the next two months."
- "Which pages should link to my pricing page?"
- "Write the SEO report for last month."

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `seo-audit` | "Audit my site" | Problems in order of importance, with the pages and the fix for each |
| `seo-content-refresh` | "Which old articles need an update?" | Fading pages, with update, merge, leave or remove for each |
| `seo-snippet-rewrite` | "Rewrite my meta descriptions" | New titles and descriptions next to the old ones |
| `seo-topic-plan` | "What should I write about next?" | Searches grouped into topics and a publishing plan |
| `seo-internal-links` | "Suggest internal links" | Which page links to which, with the anchor text and the place |
| `seo-monthly-report` | "Write my monthly SEO report" | One page: what changed, possible reasons and next steps |

## What data each skill uses

| Data | Used for |
|---|---|
| Google Search Console | All skills: clicks, impressions, positions, indexing |
| Google Analytics | Visits and results in `seo-content-refresh` and `seo-monthly-report` |
| Text of your pages (WordPress, Shopify or pasted) | `seo-content-refresh`, `seo-snippet-rewrite`, `seo-topic-plan` and `seo-internal-links` |

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or hooks of its own. What the assistant can read or change depends on the connector you add.

The skills tell the assistant to read first. Only `seo-snippet-rewrite` and `seo-monthly-report` can save something, such as a new title or a report document, and only if your connector supports it. They show you the exact text and wait for your yes. That is an instruction, not a technical lock, so connect only what you need and check the permissions of your connector.

## If something does not work

- **The assistant says there is no data:** check that your connector is signed in and can see the right Search Console property, or add an export.
- **The numbers look incomplete:** Search Console lags about three days, and very long lists can be cut. Ask for a shorter period or one section of the site.
- **A title cannot be saved:** your connector may only read. Copy the text and paste it in your site admin.

## Privacy and support

The plugin collects nothing and stores nothing. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
