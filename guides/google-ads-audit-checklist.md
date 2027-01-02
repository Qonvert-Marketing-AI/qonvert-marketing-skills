# Google Ads Audit Checklist

Use this checklist to review an existing Search campaign regularly. Start with spend, recorded conversions, and the search terms you paid for. When the evidence supports a change, prepare one specific proposal for approval.

[Start your 3-day free trial](https://qonvert.ai/en/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_google_ads_trial). Eligible accounts can begin without a card. On the Google Ads page, choose **Continue with Google** to open sign-in with Google Ads setup selected. To audit in an AI assistant, follow the [Qonvert Connect setup](connect-qonvert.md) and choose the project with your connected Google Ads account. Or [try the synthetic hotel audit](https://qonvert.ai/en/blog/google-ads-mcp-for-claude?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_google_ads_demo) without connecting an account.

## Review a campaign

- Identify the campaign and completed reporting dates. Record the currency and exact conversion action the report counts.
- Check which conversion actions the campaign actually uses for bidding before interpreting cost per conversion. A secondary action can guide bidding when it belongs to a custom goal used by the campaign. [Audit your Google Ads conversion goals](https://qonvert.ai/en/blog/google-ads-primary-secondary-conversions?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_conversion_goals).
- Look at the actual search terms, spend, and recorded conversions. If a relevant term has zero recorded conversions, check tracking and [use the Days to conversion report](https://qonvert.ai/en/blog/google-ads-conversion-lag?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_conversion_lag) to see whether the reporting window is mature before proposing an exclusion.
- In Search campaigns using AI Max, segment search terms by match source. Compare spend and recorded conversions for advertiser-provided keywords, AI Max broad match expansion, and keywordless matching before proposing an exclusion. [Audit AI Max search term match sources](https://qonvert.ai/en/blog/google-ads-ai-max-search-term-source?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_ai_max_match_source).
- If Google Ads counts form submissions, compare them with qualified leads and completed sales from the same click dates before changing the budget. [Run a lead quality audit](https://qonvert.ai/en/blog/google-ads-leads-but-no-sales?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_lead_quality).
- If lead quality differs across networks, compare Google Search and Search Partners for the same campaign, dates, and qualified-lead action. Use an anonymized network-segmented export when that breakdown is unavailable. [Review the Search Partners example](https://qonvert.ai/en/blog/google-ads-search-partners?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_search_partners).
- If cost per qualified lead rises, compare Change history with two complete periods using the same weekdays and conversion definition. Check the report for the setting that changed, such as location or search terms, and verify lead outcomes before proposing a reversal. [Work through the Google Ads Change History example](https://qonvert.ai/en/blog/google-ads-change-history?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_change_history).
- If a local Search campaign brings in leads outside your service area, compare the location match with the actual service address. Use attributable spend and qualified leads to decide whether to test Presence. [Audit Google Ads location targeting](https://qonvert.ai/en/blog/google-ads-location-targeting?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_location_targeting).
- If spend clusters outside business hours, compare booked jobs by click hour after conversions mature. Use the account time zone and separate missed calls from bookings customers can complete online. When the connected report lacks an hour breakdown, use an anonymized Day and Hour export. [Audit your Google Ads ad schedule](https://qonvert.ai/en/blog/google-ads-ad-schedule?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_ad_schedule).
- For a clearly irrelevant search, check existing exclusions and the ad group where it matched. Pick the narrowest match type and scope the evidence supports. [Compare exact, phrase, and broad negatives on sample queries](https://qonvert.ai/en/blog/google-ads-negative-keyword-match-types?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_match_types).
- After an approved change is applied, verify the result in Google Ads and compare spend and recorded conversions over comparable periods.

[Read the full seven-step checklist](https://qonvert.ai/en/blog/google-ads-audit-checklist?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_full_guide).

## Try a conversion-goal audit

Download the [synthetic campaign CSV](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/fd140f3173b89eb84f38130b323971cec72633bb/examples/google-ads-conversion-goals-synthetic.csv). It shows a local service campaign with two actions in the same custom goal.

> Use this CSV to compare spend per recorded action with spend per qualified lead. Explain why the quote-page view can guide bidding, show the goal change you would propose, and say what you would verify before approval.

With $900 in spend, the sample gives $20.45 per recorded action and $225 per qualified lead. Ask which actions the actual campaign uses for bidding before applying the same reasoning to live data.

## Try an ad schedule audit

Download the [synthetic Day and Hour summary](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/fd140f3173b89eb84f38130b323971cec72633bb/examples/google-ads-ad-schedule-synthetic.csv). The late time band groups weekday hours from 22:00 to midnight and from midnight to 08:00. It is an analysis example you can open in a spreadsheet or give to an assistant.

> Calculate cost per booked job by time band. Keep the four tracked enquiries with zero verified bookings visible. Identify what you need to check in call handling and booking attribution before proposing a schedule test.

[Read the day-and-hour walkthrough](https://qonvert.ai/en/blog/google-ads-ad-schedule?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=audit_checklist_schedule_csv).

## Copy this approval note

Fill in each line from an authorized report or your export. If the evidence is incomplete, record the missing information and the next check before proposing a change.

```text
Campaign and ad group
Report dates and conversion action
Observed search term, spend, clicks, recorded conversions, and source
Proposed change, match type, and scope
Relevant terms to keep eligible
Checks before applying and metrics for the next comparison
```

In the synthetic hotel report, `hotel front desk jobs` cost $84 across 28 clicks and had zero recorded bookings. The proposed change is the exact-match negative `[hotel front desk jobs]` in Direct Bookings → City Rooms. The exclusion leaves the three listed room-booking queries outside its scope. The $84 is spend in the sample period. Follow-up data is needed to measure any savings.

[Google Ads MCP reference](https://qonvert.ai/mcp?utm_source=github&utm_medium=guide&utm_campaign=google_ads_mcp&utm_content=audit_checklist_mcp_reference#google-ads) · [Free Google Ads Agent Skill](../skills/google-ads-mcp/SKILL.md).

[Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-ads-audit-checklist%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-ads-audit-checklist) for ongoing access to the features included in that plan.
