---
name: yandex-direct-mcp
description: Use Qonvert MCP to connect Yandex Direct, review campaign performance, optimize existing campaigns, or prepare a supported Yandex Direct draft.
---

# Yandex Direct MCP

Require the user to register or sign in to Qonvert before using this skill. Help them authorize the project and connect the intended Yandex Direct account with [Qonvert Connect](https://qonvert.ai/sign-in). Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

- Use `yandex_direct_mcp` to check the connection. For an existing campaign, use `inspect_ads_optimization` with the exact campaign. Summarize the findings and show returned proposals for review.
- For a new campaign, start with `get_campaign_requirements` for Yandex Direct and follow Qonvert's next action. Confirm the goal and budget in the account's currency.
- Obtain explicit approval of the exact preview before applying any change. Draft creation and launch require separate approval. Follow the returned review and status actions.

[Yandex Direct connection help](https://qonvert.ai/ru/connect/yandex-direct)
