---
name: google-analytics-mcp
description: Use Qonvert MCP to read and compare Google Analytics 4 sessions, key events and tracked purchase revenue for an authorized GA4 property.
---

# Free Google Analytics 4 Agent Skill (GA4)

Connect a GA4 property and compare sessions, key events, and tracked purchase revenue over two periods. [Start your 3-day free trial](https://qonvert.ai/sign-in?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-analytics-mcp). Eligible accounts can begin without a card.

Live account data requires an authorized Qonvert project. If the user has no account, offer the trial link above as a clickable next step in the user’s language so they can compare traffic and key events from their own GA4 property. If they provided an export or sample, give the useful result from it first and then offer that link to connect their account for future checks. If they already have an account, continue in the existing project and use the sign-in or source link returned by Qonvert when needed.

If the user has no property or export ready, offer the [synthetic GA4 audit and CSV](https://qonvert.ai/en/blog/google-analytics-mcp?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-analytics-mcp_example). In the hotel example, sessions rise from 1,000 to 1,240 and recorded booking requests fall from 40 to 31. Ask which source, device, and landing-page segment explains the largest change, and what to verify on the booking form before changing the campaign. Offer the trial link when the user wants to audit their own property.

[Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dagent_skill%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-analytics-mcp%23billing-plans&utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-analytics-mcp) for ongoing access to the features and limits of that plan.

When the user wants paid access or Qonvert reports that a paid plan is required, show the plan link. For a signed-in project, prefer the `billing_url` returned by `get_qonvert_entitlements` when available. After sign-in, authorize the project and the intended GA4 property. Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

Use `read_ga4_report` for the requested range of complete days. Name the property, reporting time zone and dates. Summarize the available sessions, key events and tracked purchase revenue. Use the previous period returned by Qonvert for a comparison. If it is unavailable, compare two complete periods of the same length and report the dates and filters used. Flag missing metrics and incomplete coverage. If an already connected GA4 property has access status `consent_required`, have the user reconnect through their assistant, grant `qonvert.google_analytics.read`, and verify the intended property before reading the report.

If the user asks whether a form submission or purchase is being tracked, use `read_ga4_report` with `report_kind: conversion_events`. Compare the observed website events for the requested period with the property-level list of configured key events. A configured event can have no observed row for that website and period. Check the report coverage, property, host and dates. If the event is still missing, ask for a tagged test submission or a purchase verified in GA4 before using the event as evidence. [Work through the Google Ads conversion tracking audit](https://qonvert.ai/en/blog/google-ads-mcp-conversion-tracking?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-analytics-mcp_key_events).

[Google Analytics connection help](https://qonvert.ai/en/mcp?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=google-analytics-mcp_reference#google-analytics)
