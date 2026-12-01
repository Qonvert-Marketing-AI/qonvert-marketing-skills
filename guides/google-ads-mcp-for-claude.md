# Google Ads MCP for Claude: Review an Existing Campaign

Use **Qonvert Marketing AI** to review one Google Ads campaign you already run. Compare spend, recorded conversions, and actual search terms. Start with one proposed change you can explain and approve.

[Start your 3-day free trial without a card](https://qonvert.ai/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=google_ads_mcp&utm_content=claude_quickstart)

## Try the review with a sample report

Download the [sample search terms CSV](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/5555d1062c5ef0e1f1c3d99adfe38dba4faeeed4/guides/examples/google-ads-search-terms-demo.csv). It contains synthetic data for a fictional hotel that runs a Search campaign. The USD report covers October 1–30, 2026. For this exercise, assume the booking action had time to report.

| Campaign | Ad group | Search term | Clicks | Spend | Recorded bookings |
| --- | --- | --- | ---: | ---: | ---: |
| Direct Bookings | City Rooms | hotel front desk jobs | 28 | $84 | 0 |
| Direct Bookings | City Rooms | hotel rooms near central station | 36 | $108 | 6 |
| Direct Bookings | City Rooms | book hotel room downtown | 24 | $72 | 3 |
| Direct Bookings | City Rooms | downtown hotel weekend deals | 16 | $48 | 2 |

Attach the CSV in Claude and ask:

> Review the attached Google Ads search terms for October 1–30 using recorded bookings as the outcome. Reconcile the shown clicks, spend, and bookings. Propose one change with its campaign, ad group, exact search term, and evidence. Explain what I should verify before approving it. Leave the change pending.

The four rows total **104 clicks, $312 in spend, and 11 recorded bookings**. One candidate is the exact-match negative keyword `[hotel front desk jobs]` in **Direct Bookings → City Rooms**. Its $84 in spend produced zero recorded bookings in this sample, and the words suggest job-seeking intent. Keep the three booking queries eligible. Check existing exclusions, conversion lag, and the exact affected ad group before approving. The [open ad review skill](../skills/review-ad-performance/SKILL.md) describes how to handle missing evidence.

The exercise uses just the sample file. The spend is historical within the demo, and future savings are unmeasured.

If you approve a supported change in Qonvert, confirm it in the intended ad group after application. Compare job-seeker spend and recorded bookings across comparable reporting periods with the same conversion definition. [Google Ads search terms](https://support.google.com/google-ads/answer/2472708?hl=en) · [Conversion lag](https://support.google.com/google-ads/answer/9347065?hl=en) · [Negative keywords](https://support.google.com/google-ads/answer/2453972?hl=en)

## Connect your own account

Qonvert Connect uses one Streamable HTTP MCP endpoint, `https://mcp.qonvert.ai/mcp`. In Claude, use **Customize → Connectors → Add custom connector** if your plan and workspace allow it. For Claude Code, run the command below. Reuse an existing Qonvert connection when available. [Claude connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) · [Claude Code MCP](https://code.claude.com/docs/en/mcp)

```sh
claude mcp add --transport http qonvert https://mcp.qonvert.ai/mcp
```

For Codex, use the same endpoint.

```sh
codex mcp add qonvert --url https://mcp.qonvert.ai/mcp
```

1. Follow the client's OAuth prompt, choose the intended Qonvert project, and connect or select your Google Ads account. Grant access only to that source.
2. Check the project with `get_project` and discover tools available in your client. Use the Google Ads Optimization entry to check readiness. Report and preparation access depends on your client, project permissions, plan, and the account connection.
3. When the workflow is available, ask for the same campaign review using your account. Open a returned recommendation or setup link in Qonvert and review the evidence before approving any change.

[Google Ads Optimization setup](https://qonvert.ai/connect/google-ads-optimization) · [Google Ads MCP tools and permissions](https://qonvert.ai/connect/google-ads?utm_source=github&utm_medium=guide&utm_campaign=google_ads_mcp&utm_content=claude_source_docs) · [Connect Qonvert skill](../skills/connect-qonvert/SKILL.md)

## Check tracking on a campaign link

As a separate free check, ask which core UTM tag is missing from `https://example.com/rooms?utm_source=google&utm_medium=cpc`. The public `check_marketing_tracking_url` tool identifies `utm_campaign` from the supplied URL without an account. Test an approved visit separately to check redirects and event recording. [Google Ads audit checklist](google-ads-audit-checklist.md) · [Qonvert MCP in Glama](https://glama.ai/mcp/connectors/ai.qonvert/qonvert)
