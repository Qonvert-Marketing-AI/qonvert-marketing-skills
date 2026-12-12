# Google Analytics MCP (GA4 MCP)

[Start your 3-day free trial](https://qonvert.ai/sign-in?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=google-analytics-mcp), connect the intended GA4 property, then authorize it for your assistant. [Connection guide](connect-qonvert.md)

Eligible Qonvert accounts can start a trial. [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-analytics-mcp%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-analytics-mcp) for ongoing access to the features included in that plan.

## Compare two complete periods

> For the GA4 property connected to this Qonvert project, compare the last seven complete days with the preceding seven in the property’s timezone. Show sessions and key events. If purchase revenue is available, show the reported amount and currency. Name the key event if the data identifies it, and flag any missing coverage.

The first report comes from the selected GA4 property. If `read_ga4_report` is blocked, ask your assistant to run `list_connections` and check for the Google Analytics read permission (`qonvert.google_analytics.read`). Approve it in the same MCP client when requested, then retry the same dates for that property.

## Try the comparison with sample data

[Open the GA4 walkthrough and synthetic CSV](https://qonvert.ai/en/blog/google-analytics-mcp?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=ga4_sample_report). In its two 28-day periods, sessions grew from 1,000 to 1,240 and recorded leads fell from 40 to 31. Recorded leads per session went from 4.0% to 2.5%. The biggest drop was in `google / cpc`, with 10 fewer recorded leads. Check whether a successful form submission records the lead event on the mobile landing page before changing bids.

[Free Google Analytics 4 Agent Skill (GA4)](../skills/google-analytics-mcp/SKILL.md)
