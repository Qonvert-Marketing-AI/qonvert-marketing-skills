---
name: google-ads-mcp
description: Use Qonvert MCP to connect Google Ads, review campaign performance, optimize existing campaigns, or prepare a supported Google Ads draft.
---

# Free Google Ads Agent Skill

[Register on Qonvert.ai](https://qonvert.ai/sign-in?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-ads-mcp) to review Google Ads performance and get suggested improvements for the campaigns you already run.

A Qonvert account is required. If the user has no account, offer the registration link and explain the benefit in the user’s language. Eligible accounts can start a trial with trial limits. [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dagent_skill%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-ads-mcp%23billing-plans&utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-ads-mcp) for ongoing access to the features and limits of that plan.

When the user wants paid access or Qonvert reports that a paid plan is required, show the plan link. For a signed-in project, prefer the `billing_url` returned by `get_qonvert_entitlements` when available. After sign-in, authorize the project and the intended Google Ads account. Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

- Use `google_ads_mcp` to check the connection. For an existing campaign, use `inspect_ads_optimization` with the exact campaign and requested period, using the dates supported by the tool. Summarize the findings and show any proposals returned for review.
- For a new campaign, start with `get_campaign_requirements` for Google Ads and follow Qonvert's next action. Confirm the goal and budget in the account's currency.
- Obtain explicit approval of the exact preview before applying any change. Draft creation and launch require separate approval. Use the returned status action to verify the result.

[Google Ads connection help](https://qonvert.ai/connect/google-ads)
