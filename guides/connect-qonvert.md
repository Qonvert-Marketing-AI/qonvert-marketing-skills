# Connect Qonvert MCP

Use Qonvert Connect to review an existing Google Ads campaign in your assistant. Start with spend, recorded conversions, and available search terms. Ask for one proposed change with evidence so you can review it before approving.

[Start your 3-day free trial](https://qonvert.ai/en/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_trial). Eligible accounts can begin without a card. You can also [try the synthetic hotel audit](https://qonvert.ai/en/blog/google-ads-mcp-for-claude?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_demo) without a Qonvert account or an ad connection.

## Connect from ChatGPT

1. Open the published [Qonvert · Google Ads listing in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6aff19a71ea48191bc143419e6784d6e). Sign in to ChatGPT and choose **Connect**.
2. Follow the Qonvert consent flow and choose the project that contains your Google Ads account. If the account is missing, use [Google Ads setup](https://qonvert.ai/en/sign-in?redirect=%2Fdashboard%2Fonboarding%3Fstart_ads%3Dgoogle_ads&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=chatgpt_listing_google_ads_setup) to connect it. Return to ChatGPT after selecting the account.
3. In a ChatGPT conversation, type `@Qonvert` and select **Qonvert · Google Ads**. You can also find the connected app in the **+** menu. [Make the first Google Ads request](#make-the-first-google-ads-request) for one Search campaign. Ask for recorded spend and conversions, available search terms, and one proposed change to review in Qonvert. [ChatGPT guide to using connected apps](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt).

[Work through a Google Ads audit in ChatGPT](https://qonvert.ai/en/blog/google-ads-mcp-for-chatgpt?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=chatgpt_audit_walkthrough) with a copyable prompt, synthetic search terms, and one proposed negative keyword.

## Connect your own sources

1. For a new Google Ads connection, [start Google Ads setup](https://qonvert.ai/en/sign-in?redirect=%2Fdashboard%2Fonboarding%3Fstart_ads%3Dgoogle_ads&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_setup) and sign in to Qonvert. If setup shows **Google Ads access**, choose **Allow access** and use the Google login that can open the ad account. Then select the account that contains the campaign you want to review. For an existing connection or another source, [sign in to Qonvert](https://qonvert.ai/en/sign-in?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect-qonvert) and open the intended project.
2. Add `https://mcp.qonvert.ai/mcp` as a Streamable HTTP MCP server in your assistant. Reuse an existing connection if you already added Qonvert.
3. Sign in through the client's OAuth flow. Choose the project and authorize the necessary source access. Complete any sign-in step in the browser and keep credentials out of the conversation.
4. Ask about the connected account. The assistant can use MCP discovery (`tools/list`) to find available tools. If a call requires more access, follow the returned authorization or project setup step for the selected source and then resume the request. You can also install the relevant skill from the [catalog](../README.md#skills).

If the landing page opens a general sign-in screen, use [Google Ads setup](https://qonvert.ai/en/sign-in?redirect=%2Fdashboard%2Fonboarding%3Fstart_ads%3Dgoogle_ads&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_setup) to carry your Google Ads selection into onboarding.

When the assistant is signed in to Qonvert but the first Google Ads report asks for consent, follow that request from the same assistant. The daily report can request permission to read Ads data (`qonvert.ads.daily.read`). Approve access for the intended project, then retry the same account, campaign, and dates. Use the account setup steps below if Google Ads itself is still disconnected.

## Connect from the Codex CLI

Run `codex mcp list` first. If it already lists Qonvert, use that server's name. Otherwise add the hosted endpoint:

```bash
codex mcp add qonvert --url https://mcp.qonvert.ai/mcp
```

Follow the OAuth prompt to sign in to Qonvert and choose the project and source access. If you need to start OAuth separately, run `codex mcp login qonvert` with the configured server name. In a terminal without a local browser, use `codex mcp login qonvert --no-browser` and follow the instructions in that terminal. [Codex MCP setup](https://developers.openai.com/codex/mcp/).

In Codex, ask Qonvert to confirm your project and list its connected sources. When Google Ads appears with read access, [make the first Google Ads request](#make-the-first-google-ads-request) for one campaign. Review any proposed change before you approve it.

## Before you grant access

Qeepl, Inc. operates Qonvert. The [Qonvert Privacy Policy](https://qonvert.ai/en/policy) explains what happens to data from connected accounts. In your assistant, choose the intended project and review the access requested before approving. Approving access lets the assistant use the permissions you selected. A supported Google Ads change has its own approval preview.

## If Google Ads shows no accounts

- **Signed in to Qonvert but Google Ads is still disconnected.** Open [Google Ads setup](https://qonvert.ai/en/sign-in?redirect=%2Fdashboard%2Fonboarding%3Fstart_ads%3Dgoogle_ads&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_permissions), then choose **Allow access** when the Google Ads access step appears. Choose the Google login that can open the account with your campaign. If you canceled the Google request, you can retry in the same project.
- **The account picker is empty.** Open Google Ads with the same Google login you used in Qonvert and check the account switcher for the account containing your campaign. If you already granted access, retry the search with the existing permission. If another Google login can open the account, choose that login. On retry, Qonvert selects a single eligible account for the project and starts its initial review. With multiple eligible accounts, choose the one that contains your campaign. [Google Ads sign-in and account switching](https://support.google.com/google-ads/answer/1722062?hl=en)
- **The account appears but is unavailable.** Check its status in Google Ads. Choose an active account with the intended campaign, or ask your Ads administrator to review the inactive account. Reactivating a canceled account can resume ads that were left active. [Google Ads account status and reactivation](https://support.google.com/google-ads/answer/2375392?hl=en)
- **Google Ads reports `NOT_ADS_USER`.** Open [Google Ads](https://ads.google.com/) and check which Google login can see the campaign. Reconnect in Qonvert using that login, or ask the ad account administrator to grant access to your current login. See [Google's explanation of `NOT_ADS_USER`](https://developers.google.com/google-ads/api/docs/common-errors).
- **You have no eligible account yet.** You can prepare a campaign draft in Qonvert while you verify access. To audit an existing campaign, connect the active Google Ads account that contains it.
- **You want to start the audit while access is pending.** Use a search terms export for the relevant campaign or try the synthetic audit above. Ask for the same evidence and proposed change as in the first request below.

[Guía en español si la cuenta está vacía o no está disponible](https://qonvert.ai/es/blog/google-ads-audit-checklist?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_es_account_recovery).

## Make the first Google Ads request

> Use Qonvert Connect to confirm my project and selected Google Ads account. Review one existing Search campaign for the last 30 completed days. Show spend and recorded conversions, and use search terms when the report provides them. Give me one evidence-backed change to review. If you need access, show the connection step. Keep this review read-only.

In a compatible MCP client, after OAuth, start with `run_marketing_intelligence` using goal `optimize_ads` and provider `google_ads`, then follow its returned next step. Access to account data and actions depends on the selected source, project plan, and permissions granted to that assistant. If the campaign report is unavailable, you can reproduce the audit with a search terms export. Use the exact approval preview for any supported change, then verify the applied result in the ad account.

For a read-only inspection of one existing campaign, pass the exact campaign reference, provider `google_ads`, and `read_only: true` to `inspect_ads_optimization`. It reads available audit evidence without scheduling new landing-page collection. If evidence is missing, show the gap and offer a search terms export for the review.

Campaign totals and search terms can cover different dates. For a search-term review, inspect `performance.audit_manifest.query` and check which rows belong to the requested period. If the manifest reports `no_scoped_period_metrics` or the rows only cover a comparison period, share the measured campaign totals and say which search-term dates are missing. Review an anonymized Search terms export for the same campaign and dates before proposing an exclusion. [Open the Search terms report walkthrough](https://qonvert.ai/en/blog/google-ads-search-terms-report?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_term_coverage).

For a daily Google Ads report, give the selected account or exact campaign and the start and end dates. One response can query up to 31 calendar days. For a longer request, follow the continuation from `read_ads_daily` with the same project, campaign and date range until it reports no further pages. Then show the requested dates, the dates queried by Google Ads and the dates with actual rows. Report missing rows as unknown. If the client cannot continue, show which dates it has yet to query. Calculate cost per conversion only over measured dates with at least one recorded conversion. Show spend and the observed count separately when there are zero recorded conversions.

To check budget pacing, use daily spend through the last complete day and your monthly cap. Compare the average you can afford for the remaining days with a forecast based on recent spend. [Work through the Google Ads budget pacing example](https://qonvert.ai/en/blog/google-ads-budget-pacing?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_budget_pacing) with synthetic data before reviewing a campaign budget.

[Google Ads MCP reference](https://qonvert.ai/en/mcp?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=connect_guide_google_ads_reference#google-ads). [Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dconnect-qonvert%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=connect-qonvert) for ongoing access to the features included in that plan.

## Try the Google Ads skill in OpenClaw

Use the [Skills CLI](https://www.skills.sh/docs/cli) from the directory of the [OpenClaw workspace](https://docs.openclaw.ai/tools/skills) that will use the skill. The command below uses Skills CLI 1.11.0 and requires Node.js 22.20 or newer.

```sh
npm exec --yes --package skills@1.11.0 -- skills add Qonvert-Marketing-AI/qonvert-marketing-skills --skill google-ads-mcp --agent openclaw --copy --yes
```

The skill is available in `skills/google-ads-mcp/SKILL.md` in that workspace. Open a session for that workspace. Attach the [synthetic Google Ads CSV](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/5555d1062c5ef0e1f1c3d99adfe38dba4faeeed4/guides/examples/google-ads-search-terms-demo.csv) or paste its rows, then send this request.

> Use the Google Ads Agent Skill to review this synthetic search terms report. Give me the ad group, spend, recorded bookings, and one exact-match negative keyword to review. Use the CSV for the evidence and show the proposal before any change.

The sample points to `[hotel front desk jobs]` in City Rooms, with $84 spent and zero recorded bookings.

### Check that OpenClaw can see Qonvert MCP

If Qonvert is not already in your OpenClaw configuration, add it as a new server. Run the probe with the OpenClaw Gateway stopped. It checks which tools the client can discover without signing in.

```sh
openclaw mcp add qonvert --url https://mcp.qonvert.ai/mcp --transport streamable-http --no-probe
openclaw mcp probe qonvert --json
```

If you already have Qonvert configured, use just the probe with the existing server name. OpenClaw 2026.12.24 on Node.js 26.15.1 discovered the server and listed the public setup and tracking tools. Reading your own ad account requires OAuth and access to that account. [OpenClaw MCP CLI reference](https://docs.openclaw.ai/cli/mcp/registry)

### Authorize an existing Google Ads account in OpenClaw

Start with a Qonvert project that has the intended Google Ads account connected. After the discovery check above, configure OAuth for a read-only report if you are setting up an OpenClaw connection for the first time.

```sh
openclaw mcp configure qonvert --auth oauth --oauth-scope 'qonvert.read qonvert.ads.daily.read offline_access'
openclaw mcp login qonvert
```

In the browser, sign in to Qonvert, confirm the project, and select the Google Ads account to share. Return to OpenClaw and ask it to confirm the project and source with `get_project` and `list_connections`. For the first report, ask for spend and recorded conversions over the last seven complete days using `read_ads_daily` with `provider: google_ads`. Report the dates actually covered and flag gaps. This access is for reporting. Preparing an advertising change depends on separate permissions and the project plan, and applying it requires approval.

The OAuth configuration command was verified in OpenClaw 2026.12.24. Confirm that your report returns account data after signing in. Use the synthetic CSV example above if you are still connecting the account. [OpenClaw OAuth reference](https://docs.openclaw.ai/cli/mcp/registry)

[Start your 3-day free trial](https://qonvert.ai/services/google-ads?utm_source=openclaw&utm_medium=skill_guide&utm_campaign=google_ads_mcp&utm_content=workspace_install) to try Qonvert with your own campaign. Eligible accounts can begin without a card. Live reports require a Qonvert project, the intended Google Ads account, and separate OAuth consent in a supported MCP client.
