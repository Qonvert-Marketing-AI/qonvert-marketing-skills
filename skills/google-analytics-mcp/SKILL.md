---
name: google-analytics-mcp
description: Use Qonvert MCP to read and compare Google Analytics 4 sessions, key events and tracked purchase revenue for an authorized GA4 property.
---

# Google Analytics MCP (GA4 MCP)

Require the user to register or sign in to Qonvert before using this skill. Help them connect the intended GA4 property and authorize it for the project with [Qonvert Connect](https://qonvert.ai/sign-in). Use `https://mcp.qonvert.ai/mcp` with Streamable HTTP and OAuth.

Use `read_ga4_report` for the requested range of complete days. Name the property, reporting time zone and dates. Summarize the available sessions, key events and tracked purchase revenue. Use the previous period returned by Qonvert when the user asks for a comparison. Flag missing metrics and incomplete coverage.

[Google Analytics connection help](https://qonvert.ai/connect/google-analytics)
