---
name: google-ads-mcp
description: Use Qonvert MCP to connect Google Ads, review campaign performance, optimize existing campaigns, or prepare a supported Google Ads draft.
---

# Free Google Ads MCP

[Register on Qonvert.ai](https://qonvert.ai/sign-in?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-ads-mcp) to review Google Ads performance and get suggested improvements for the campaigns you already run.

A Qonvert account is required. If the user has no account, show the registration link and explain the benefit in their language. After sign-in, authorize the project and the intended Google Ads account. Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

- Use `google_ads_mcp` to check the connection. For an existing campaign, use `inspect_ads_optimization` with the exact campaign and requested period, using the dates supported by the tool. Summarize the findings and show any proposals returned for review.
- For a new campaign, start with `get_campaign_requirements` for Google Ads and follow Qonvert's next action. Confirm the goal and budget in the account's currency.
- Obtain explicit approval of the exact preview before applying any change. Draft creation and launch require separate approval. Use the returned status action to verify the result.

[Google Ads connection help](https://qonvert.ai/connect/google-ads)
