# Google Ads MCP for Claude

Use Qonvert Connect to review an existing Google Ads campaign in Claude. Check spend, recorded conversions, and available search terms, then ask for one change with evidence you can review.

[Start your 3-day free trial](https://qonvert.ai/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_search_terms_trial). Eligible accounts can begin without a card.

## Try the audit with sample data

[Open the synthetic hotel CSV](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/5555d1062c5ef0e1f1c3d99adfe38dba4faeeed4/guides/examples/google-ads-search-terms-demo.csv) and attach it to Claude. You can run the exercise before connecting an Ads account.

> Read this synthetic Search Terms export. Show the campaign and ad group, total spend and recorded bookings. Pick one search term for an exact-match exclusion and explain why its intent differs from the offer. List the terms that should stay eligible and what to check before approval.

The expected result is one proposal for the City Rooms ad group: add `[hotel front desk jobs]` as an exact-match negative because the query is about employment. It accounted for $84 of $312 in sample spend and recorded zero bookings. The three room-related terms recorded 11 bookings and stay eligible. Check existing negatives before approval. After applying a supported change to your own account, verify it in Google Ads and compare the same ad group over comparable periods after conversions have had time to arrive. [Full walkthrough for Claude and Claude Code](https://qonvert.ai/blog/google-ads-mcp-for-claude?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_search_terms_demo).

## Review your own campaign

[Register or sign in](https://qonvert.ai/sign-in?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=google-ads-mcp-for-claude) to Qonvert and connect the intended Google Ads account. Add Qonvert Connect to Claude, authorize the project, and install the [Free Google Ads Agent Skill](../skills/google-ads-mcp/SKILL.md). See the [connection guide](connect-qonvert.md).

Ask Claude to review an existing campaign by name or ID, show its findings for a specific period, and propose one change for your review. Use the setup link when the selected account or report needs additional access.

## Continue after the trial

[Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-ads-mcp-for-claude%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-ads-mcp-for-claude) for ongoing access to the features included in that plan.
