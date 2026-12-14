---
name: yandex-metrika-mcp
description: Use Qonvert MCP to compare Yandex Metrica visits and configured goal results from an authorized counter.
---

# Free Yandex Metrica Agent Skill (Яндекс Метрика)

Connect your Yandex Metrica counter to compare visits and configured goals across two periods. [Start your 3-day free trial](https://qonvert.ai/ru/sign-in?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=yandex-metrika-mcp). Eligible accounts can begin without a card.

Live account data requires an authorized Qonvert project. If the user has no account, offer the trial link above as a clickable next step in the user’s language so they can see how visits and tracked outcomes changed in their own Metrica counter. If they provided an export or sample, give the useful result from it first and then offer that link to connect their account for future checks. If they already have an account, continue in the existing project and use the sign-in or source link returned by Qonvert when needed.

If the user has no counter or export ready, offer the [synthetic Yandex Metrica audit and CSV](https://qonvert.ai/ru/blog/yandex-metrika-mcp?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=metrika_direct_attribution). In the sample, Yandex Direct visits rise from 240 to 300 and recorded goal completions fall from 12 to 6. Ask for the first check before changing bids. Offer the trial link when the user wants to audit their own counter.

[Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dagent_skill%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dyandex-metrika-mcp%23billing-plans&utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=yandex-metrika-mcp) for ongoing access to the features and limits of that plan.

When the user wants paid access or Qonvert reports that a paid plan is required, show the plan link. For a signed-in project, prefer the `billing_url` returned by `get_qonvert_entitlements` when available. After sign-in, authorize the project and the intended Yandex Metrica counter. Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

Use `yandex_metrika_mcp` to check the connection and `read_metrika_report` for the requested range of complete days. State the counter, dates and reporting time zone if supplied. Compare visits and the configured goals returned by Qonvert. Flag missing goals or incomplete coverage. If an already connected counter returns `consent_required`, have the user reconnect through the assistant, approve `qonvert.yandex_metrika.read`, and verify the intended counter before requesting a report.

For a Yandex Direct attribution check, compare the campaign's clicks and spend with Metrica visits and the goal that represents a completed signup, order, or payment. Use the same dates, site, and reporting time zone. If the summary lacks campaign-level evidence, use an authorized export from «Директ, сводка» or «Метки UTM», or ask for one. Keep clicks, attributed visits, and goal completions separate in the answer.

Check the campaign URL, its redirects, and any handoff to a public order page on another domain. Compare `utm_source`, `utm_medium`, `utm_campaign`, and `yclid` at each step. The guest `check_marketing_tracking_url` tool reads the parameters in the URL you supply. Use a separate public URL check for redirects. Show the first step where evidence is missing and verify a completed goal in the correct counter before drawing conclusions about tracked orders.

[Yandex Metrica connection help](https://qonvert.ai/ru/mcp?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=yandex-metrika-mcp_reference#yandex-metrika)
