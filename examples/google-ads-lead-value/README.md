# Google Ads lead value example

These two CSV files contain synthetic data for a local installation business. The cohort is defined by inquiry date. The CRM outcomes had time to come in, and the example assumes all recorded inquiries match unique leads. Contribution per sale is collected revenue less variable costs, before advertising.

Give your assistant the [Google Ads report](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/741ae455aa6469f30cd1ab166ec09290d85dd57c/examples/google-ads-lead-value/google-ads-synthetic.csv) and the [CRM outcomes](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/741ae455aa6469f30cd1ab166ec09290d85dd57c/examples/google-ads-lead-value/crm-outcomes-synthetic.csv), then ask:

> Match the Google Ads rows to CRM outcomes by campaign, inquiry cohort, and currency. Calculate CRM match coverage, the close rate, cost per recorded inquiry, and estimated contribution per matched inquiry. Recommend one campaign to audit and tell me what to confirm before proposing a budget change for my approval.

| Campaign | Match coverage | Close rate | Cost per inquiry | Estimated value per inquiry |
| --- | ---: | ---: | ---: | ---: |
| General Search | 100% | 8.33% | $20 | $15 |
| Installation Quotes | 100% | 25% | $30 | $45 |

Audit General Search first. Its estimated contribution per inquiry is below the advertising cost per inquiry. Ask for search terms and a breakdown of inquiries by qualification. Compare another complete cohort before changing budget.

[Read the guide to calculating Google Ads lead value](https://qonvert.ai/en/blog/google-ads-lead-value?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=google_ads_lead_value&utm_content=sample_guide).

[Start your 3-day free trial](https://qonvert.ai/en/services/google-ads?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=google_ads_lead_value&utm_content=sample_trial) to review an existing campaign. Use your own CRM outcomes to estimate lead value. [Google Ads MCP reference](https://qonvert.ai/en/mcp?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=google_ads_lead_value&utm_content=sample_mcp#google-ads).
