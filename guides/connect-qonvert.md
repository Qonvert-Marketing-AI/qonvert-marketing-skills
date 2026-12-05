# Connect Qonvert MCP

Use Qonvert Connect to review an existing Google Ads campaign in your assistant. Start with spend, recorded conversions, and available search terms. Ask for one proposed change with evidence so you can review it before approving.

[Start your 3-day free trial](https://qonvert.ai/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_trial). Eligible accounts can begin without a card. You can also [try the synthetic hotel audit](https://qonvert.ai/blog/google-ads-mcp-for-claude?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_demo) without a Qonvert account or an ad connection.

## Connect your own sources

1. [Sign in to Qonvert](https://qonvert.ai/sign-in?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect-qonvert). Open the intended project and connect the account, property or counter you want to use.
2. Add `https://mcp.qonvert.ai/mcp` as a Streamable HTTP MCP server in your assistant. Reuse an existing connection if you already added Qonvert.
3. Sign in through the client's OAuth flow. Choose the project and authorize the necessary source access. Complete any sign-in step in the browser and keep credentials out of the conversation.
4. Ask about the connected account. The assistant can use MCP discovery (`tools/list`) to find available tools. If a call requires more access, follow the returned authorization or project setup step for the selected source and then resume the request. You can also install the relevant skill from the [catalog](../README.md#skills).

## Make the first Google Ads request

> Use Qonvert Connect to confirm my project and selected Google Ads account. Review one existing Search campaign for the last 30 completed days. Show spend and recorded conversions, and use search terms when the report provides them. Give me one evidence-backed change to review. If you need access, show the connection step. Keep this review read-only.

In a compatible MCP client, after OAuth, start with `run_marketing_intelligence` using goal `optimize_ads` and provider `google_ads`, then follow its returned next step. Access to account data and actions depends on the selected source, project plan, and permissions granted to that assistant. If the campaign report is unavailable, you can reproduce the audit with a search terms export. Use the exact approval preview for any supported change, then verify the applied result in the ad account.

[Google Ads MCP reference](https://qonvert.ai/mcp?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_reference#google-ads). [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dconnect-qonvert%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=connect-qonvert) for ongoing access to the features included in that plan.
