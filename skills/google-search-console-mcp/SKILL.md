---
name: google-search-console-mcp
description: Use Qonvert MCP to report Google Search Console clicks, impressions, CTR and average position for an authorized website property.
---

# Free Google Search Console Agent Skill

[Register on Qonvert.ai](https://qonvert.ai/sign-in?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-search-console-mcp) to see which pages and queries bring your site clicks from Google Search.

A Qonvert account is required. If the user has no account, offer the registration link and explain the benefit in the user’s language. Eligible accounts can start a trial with trial limits. [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dagent_skill%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-search-console-mcp%23billing-plans&utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-search-console-mcp) for ongoing access to the features and limits of that plan.

When the user wants paid access or Qonvert reports that a paid plan is required, show the plan link. For a signed-in project, prefer the `billing_url` returned by `get_qonvert_entitlements` when available. After sign-in, authorize the project and the intended Search Console property. Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

Use `google_search_console_mcp` to check the connection and `query_search_console` for the selected property and period. Choose the page or query dimension that answers the question. Report the dates and available clicks, impressions, CTR and average position. Treat omitted rows as unavailable.

[Google Search Console connection help](https://qonvert.ai/connect/google-search-console)
