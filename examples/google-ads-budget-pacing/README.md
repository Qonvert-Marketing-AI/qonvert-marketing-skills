# Google Ads budget pacing example

Use this [synthetic daily spend report](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/c1048aba1fd0f2ec5e076190c5ac5d4013eaad5d/examples/google-ads-budget-pacing/daily-spend-synthetic.csv) to see if a Search campaign is likely to exceed its monthly plan. It covers April 1–15, 2026 in the account's time zone. The business set aside $1,500 for April. The CSV stores costs in US cents.

Give your assistant the CSV and ask:

> Check the report for missing or duplicate days. For Installation Quotes, calculate spend through April 15 and the average pace over April 9–15. Use my $1,500 cap to calculate the affordable daily pace for the rest of April and the forecast if the recent pace continues. Tell me what you would verify before proposing a budget change for my approval. Leave the campaign untouched.

| Metric | Expected result |
| --- | ---: |
| Spend through April 15 | $840 |
| Average spend over April 9–15 | $62 per day |
| Remaining budget across 15 days | $660, or $44 per day |
| Forecast at the recent pace | $1,770 |
| Forecast gap | $270 above plan |

Check whether a short promotion, a schedule change, or a shift in demand made the recent week unusual. Ask for the campaign's spending limits, any shared budget, and cost per qualified lead before proposing a change. The $44 is the average that fits the remaining plan. Use Google Ads budget and billing settings to determine which adjustment is appropriate.

[Start your 3-day free trial](https://qonvert.ai/en/services/google-ads?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=google_ads_budget_pacing&utm_content=sample_trial) to review spend in an existing campaign. [Read the budget pacing walkthrough](https://qonvert.ai/en/blog/google-ads-budget-pacing?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=google_ads_budget_pacing&utm_content=sample_guide) or [open the Google Ads MCP reference](https://qonvert.ai/en/mcp?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=google_ads_budget_pacing&utm_content=sample_mcp#google-ads).
