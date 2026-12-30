# Qonvert Marketing Skills

Use a free Agent Skill to review an ad campaign, compare analytics, or find a search opportunity. Connect the relevant source in Qonvert to use these workflows with your own data in your assistant.

[Start your 3-day free trial](https://qonvert.ai/en/services/google-ads?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=qonvert_marketing_skills&utm_content=catalog_google_ads_trial) to review spend, recorded conversions, and available search terms from an existing Google Ads campaign. Eligible accounts can begin without a card.

[Connect from ChatGPT](guides/connect-qonvert.md#connect-from-chatgpt) to find the published Google Ads plugin and the first campaign review prompt.

[Try the Google Ads audit with sample data](https://qonvert.ai/en/blog/google-ads-mcp-for-claude?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=qonvert_marketing_skills&utm_content=catalog_google_ads_demo). Give your assistant the synthetic CSV and ask for one change to review. The query `hotel front desk jobs` spent $84 and recorded zero bookings in the example. Ask whether it should be an exact-match negative in the City Rooms ad group. [See a Google Ads approval card](https://qonvert.ai/en/blog/google-ads-audit-checklist?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=qonvert_marketing_skills&utm_content=catalog_google_ads_approval_card) from a separate demo campaign in Qonvert.

[Ejemplo en español para revisar un anuncio de búsqueda responsivo](examples/google-ads-responsive-search-ad-es/README.md). Usa dos CSV con datos ficticios para proponer un título y definir cómo medirlo por el costo por solicitud.

[Calculate Google Ads lead value with sample data](examples/google-ads-lead-value/README.md). Match campaign spend with synthetic CRM outcomes to see which campaign to review first.

[Forecast Google Ads month-end spend with sample data](examples/google-ads-budget-pacing/README.md). Compare the recent daily pace with a monthly cap before deciding whether to review the campaign budget.

## Connect Qonvert

1. [Register in Qonvert or sign in](https://qonvert.ai/sign-in?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=qonvert_marketing_skills&utm_content=catalog). Open your project and connect the relevant data source.
2. Add `https://mcp.qonvert.ai/mcp` to your MCP client using Streamable HTTP. Sign in through OAuth and authorize the project and source in the client.
3. Install the relevant skill folder in your assistant and ask about your connected account. [Connection guide](guides/connect-qonvert.md)

[Official MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/ai.qonvert%2Fqonvert/versions/latest) for the same Qonvert Connect server.

## Skills

| Skill | What to use it for |
| --- | --- |
| [Free Google Ads Agent Skill](skills/google-ads-mcp/SKILL.md) | Connect Google Ads, review campaign performance, optimize existing ads and prepare supported campaign drafts. [Try in OpenClaw](guides/connect-qonvert.md#try-the-google-ads-skill-in-openclaw). |
| [Free Yandex Direct Agent Skill (Яндекс Директ)](skills/yandex-direct-mcp/SKILL.md) | Connect Yandex Direct, review campaign performance, optimize existing ads and prepare supported campaign drafts. |
| [Free Google Analytics 4 Agent Skill (GA4)](skills/google-analytics-mcp/SKILL.md) | Compare sessions, key events and tracked purchase revenue from your GA4 property. [Try the demo CSV](https://qonvert.ai/en/blog/google-analytics-mcp?utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=qonvert_marketing_skills&utm_content=catalog_ga4_demo). |
| [Free Google Search Console Agent Skill](skills/google-search-console-mcp/SKILL.md) | Review organic search clicks, impressions, CTR and average position by page or query. [Try the demo CSV](guides/google-search-console-mcp.md#try-it-with-a-csv). |
| [Free Yandex Metrica Agent Skill (Яндекс Метрика)](skills/yandex-metrika-mcp/SKILL.md) | Compare visits and configured goals from your Metrica counter. |

All five skills share the same MCP connection. Qonvert runs the marketing workflows and checks project permissions and plan access. Advertising changes require confirmation of the exact proposal. [Connect catalog](https://qonvert.ai/connect) · [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dagent_skills_catalog%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dcatalog%23billing-plans&utm_source=github&utm_medium=agent_skills_catalog&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=catalog)

## Free placement directory

[Browse verified placement sites or add one through a pull request](directories/free-placements/README.md).

[MIT License](LICENSE)
