# Hopkin for Claude

**Ad performance, creative analysis and competitor ad tracking in Claude.**

Hopkin connects Claude to your Google, Meta, LinkedIn, Reddit, TikTok and ChatGPT Ads accounts, plus Mailchimp, Google Search Console and GA4. Compare performance across Meta and Google without manual reporting, run ad creative analysis and compare creatives, and track competitor ads in the Meta and LinkedIn ad libraries to see their hooks, angles, offers and creative patterns. Hopkin reads campaign data from the ad platforms and does not edit your campaigns, ads or budgets. A few tools do write: the Meta reach forecast creates a reach and frequency prediction in your Meta ad account (it commits no spend), and other tools rename, share, set the default for or revoke your Hopkin connections, track or untrack competitors, turn on creative intelligence for an ad account, send feedback to Hopkin, and create a Stripe checkout link when the organization owner asks to pay.

## What you can do

Ask Claude things like:

- *"Which Meta campaigns are above target CPA this week?"*
- *"Compare Google vs Meta spend and ROAS for the last 30 days."*
- *"Rank my creatives by CPA and show demographic breakdowns."*
- *"What hooks and offers is my top competitor running in the Meta Ad Library?"*
- *"Show me the LinkedIn Ad Library ads a competitor launched this month."*
- *"Flag any campaigns that underspent their budget this month."*
- *"How are my LinkedIn Ads performing compared to Meta this quarter?"*
- *"Which subreddits are driving the most conversions for my Reddit campaigns?"*
- *"Which search queries lost the most clicks month over month?"*

Claude answers with live data from your own accounts.

## Install

### Claude Code

```bash
/plugin marketplace add hopkin-ai/claude-plugin
/plugin install hopkin@hopkin
```

### Claude Desktop and claude.ai

Go to **Customize → Personal plugins → + → Add marketplace** and enter:

```
https://github.com/hopkin-ai/claude-plugin
```

Then install the **Hopkin** plugin.

### Connect your accounts

The plugin requires a Hopkin account. Sign up at [hopkin.ai](https://www.hopkin.ai). The first time Claude uses a Hopkin tool, it walks you through a one-time OAuth login at [app.hopkin.ai](https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=readme&utm_content=readme), where you connect the ad and analytics accounts you want Claude to read.

## What's included

One install gives you every supported platform. Each platform has a skill that teaches Claude the reporting workflows for it, and a remote MCP server that supplies the data.

| Platform | Skill | MCP server |
|---|---|---|
| Meta (Facebook/Instagram) Ads | `hopkin-meta-ads` | `https://meta.mcp.hopkin.ai/mcp` |
| Google Ads | `hopkin-google-ads` | `https://google.mcp.hopkin.ai/mcp` |
| LinkedIn Ads | `hopkin-linkedin-ads` | `https://linkedin.mcp.hopkin.ai/mcp` |
| Reddit Ads | `hopkin-reddit-ads` | `https://reddit.mcp.hopkin.ai/mcp` |
| TikTok Ads | `hopkin-tiktok-ads` | `https://tiktok.mcp.hopkin.ai/mcp` |
| ChatGPT Ads (OpenAI Ads) | `hopkin-chatgpt-ads` | `https://chatgpt.mcp.hopkin.ai/mcp` |
| Mailchimp | `hopkin-mailchimp` | `https://mailchimp.mcp.hopkin.ai/mcp` |
| Google Search Console | `hopkin-google-search-console` | `https://gcs.mcp.hopkin.ai/mcp` |
| Google Analytics (GA4) | `hopkin-google-analytics` | `https://ga4.mcp.hopkin.ai/mcp` |

The plugin contains Markdown skills and the MCP server configuration in [`.mcp.json`](.mcp.json). It ships no hooks, scripts, or executables. The skills include a tracking audit that, when Claude has control of your browser, has Claude open the site you want audited and run JavaScript in that page to read results from the Hopkin Tag Inspector Chrome extension.

## Data and privacy

- **Where data goes.** The plugin's tools run on the nine Hopkin MCP servers listed above, all on `*.mcp.hopkin.ai` over HTTPS. Those servers call each platform's official API on your behalf, using the accounts you connected at app.hopkin.ai. The tracking audit runs in your own browser, on the site you choose, with the browser access you gave Claude. The skills and servers also point to web pages such as app.hopkin.ai, each platform's ads manager, the Tag Inspector guide at hopkin.ai, and the extension's Chrome Web Store page, which you or Claude may open.
- **Authentication.** Each MCP server signs you in with your Hopkin account over OAuth. You connect each ad or analytics account at app.hopkin.ai, which stores the access Hopkin needs to call that platform's API. Most platforms connect with OAuth; ChatGPT Ads has no OAuth, so you paste a ChatGPT Ads API key into app.hopkin.ai. The plugin itself stores no credentials, and its skills tell you to enter keys at app.hopkin.ai, not in Claude.
- **No campaign edits.** The tools retrieve and analyze reporting data. They do not create, edit, pause, or delete campaigns, ads, or budgets on any platform. The Meta reach forecast creates a reach and frequency prediction in the Meta ad account; the other changes are to your Hopkin workspace itself: renaming, sharing or revoking a connection, tracking a competitor in the ad library, turning on creative intelligence for an ad account, sending feedback to Hopkin when you ask, and creating a Stripe checkout link when the organization owner asks to pay.
- **Usage logging.** Hopkin records which tools are called and with what parameters, and the services Hopkin runs on may process that data, to operate and improve the service.

See the [Privacy Policy](https://www.hopkin.ai/privacy-policy) and [Terms of Service](https://www.hopkin.ai/terms-of-service) for details.

## Feedback to Hopkin

Every Hopkin server has a `*_developer_feedback` tool (for example `meta_ads_developer_feedback`). It sends a short description of a missing capability or fault to Hopkin. Claude sends it only when you ask it to, or after asking you and getting a yes. It does not send your conversation, its history or a summary of it.

## Support

- Documentation: [hopkin.ai/docs](https://www.hopkin.ai/docs/getting-started)
- Issues and feature requests: [GitHub Issues](https://github.com/hopkin-ai/claude-plugin/issues)

## License

[MIT](LICENSE). The license covers the contents of this repository. Use of the Hopkin service is governed by the Hopkin Terms of Service.
