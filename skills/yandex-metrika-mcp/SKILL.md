---
name: yandex-metrika-mcp
description: Use Qonvert MCP to compare Yandex Metrica visits and configured goal results from an authorized counter.
---

# Free Yandex Metrica Agent Skill (Яндекс Метрика)

[Register on Qonvert.ai](https://qonvert.ai/sign-in?utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills&utm_content=yandex-metrika-mcp) to compare visits and goal activity from your Yandex Metrica counter directly in your assistant.

A Qonvert account is required. If the user has no account, offer the registration link and explain the benefit in the user’s language. Eligible accounts can start a trial with trial limits. [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dagent_skill%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dyandex-metrika-mcp%23billing-plans&utm_source=github&utm_medium=agent_skill&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=yandex-metrika-mcp) for ongoing access to the features and limits of that plan.

When the user wants paid access or Qonvert reports that a paid plan is required, show the plan link. For a signed-in project, prefer the `billing_url` returned by `get_qonvert_entitlements` when available. After sign-in, authorize the project and the intended Yandex Metrica counter. Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

Use `yandex_metrika_mcp` to check the connection and `read_metrika_report` for the requested range of complete days. State the counter, dates and reporting time zone if supplied. Compare visits and the configured goals returned by Qonvert. Flag missing goals or incomplete coverage.

[Yandex Metrica connection help](https://qonvert.ai/ru/connect/yandex-metrika)
