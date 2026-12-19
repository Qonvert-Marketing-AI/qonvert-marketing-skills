# Google Search Console MCP

Find a page that appears for a relevant Google search but earns few clicks. Use a Search Console export or an authorized property in Qonvert Connect.

[Start your 3-day free trial](https://qonvert.ai/sign-in?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=google-search-console-mcp). Eligible accounts can begin without a card.

## Try it with a CSV

[Open the synthetic bike repair CSV](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/fd140f3173b89eb84f38130b323971cec72633bb/examples/google-search-console-bike-repair.csv) and attach it to your assistant. You can also paste these rows:

```csv
query,page,impressions,clicks,average_position
bike puncture repair booking,/repair,4500,45,6.4
bike repair near me,/workshop,1200,84,4.1
cycling routes,/blog/routes,5000,25,12.2
```

> This is synthetic Search Console data for a bike repair shop. Pick one page and query worth reviewing. Show the clicks, impressions, CTR, and why the query fits the service. Tell me what to check on the page before proposing a new title.

Start with `/repair`. The booking query received 45 clicks from 4,500 impressions, a 1% click-through rate (CTR), and it matches a service the shop offers. Check that the page lets people book before drafting a title that mentions online booking. Compare the same page and query after 28 comparable days with the same search type, country, and device filters. [Full walkthrough](https://qonvert.ai/blog/google-search-console-mcp?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=search_console_csv_demo)

## Review your own Search Console property

Connect the intended property, then authorize read access for your assistant. [Connection guide](connect-qonvert.md) · [Free Google Search Console Agent Skill](../skills/google-search-console-mcp/SKILL.md)

If your assistant cannot read a report, ask it to run `list_connections` for the selected Qonvert project. When the property is connected and Qonvert returns a request for Search Console read access (`qonvert.search_console.read`), approve that permission in the same MCP client. Ask the assistant to rerun `query_search_console` for the same property and dates after approval.

Ask for impressions, clicks, CTR, and average position for one relevant page and query in a completed reporting period. Check page totals separately because Search Console can omit query rows. Treat missing data as unknown. Request one title suggestion for review, based on what the page already offers.

[Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-search-console-mcp%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-search-console-mcp) for ongoing access to the features included in that plan.
