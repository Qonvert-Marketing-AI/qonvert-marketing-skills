# Google Ads MCP for Claude

[Guía rápida en español](#guía-rápida-en-español)

Use Qonvert Connect to review an existing Google Ads campaign in Claude. Check spend, recorded conversions, and available search terms, then ask for one change with evidence you can review.

[Start your 3-day free trial](https://qonvert.ai/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_search_terms_trial). Eligible accounts can begin without a card. On the Google Ads page, choose **Continue with Google** to open sign-in with Google Ads setup selected.

## Try the audit with sample data

[Open the synthetic hotel CSV](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/5555d1062c5ef0e1f1c3d99adfe38dba4faeeed4/guides/examples/google-ads-search-terms-demo.csv) and attach it to Claude. You can run the exercise before connecting an Ads account.

> Read this synthetic Search Terms export. Show the campaign and ad group, total spend and recorded bookings. Pick one search term for an exact-match exclusion and explain why its intent differs from the offer. List the terms that should stay eligible and what to check before approval.

The expected result is one proposal for the City Rooms ad group: add `[hotel front desk jobs]` as an exact-match negative because the query is about employment. It accounted for $84 of $312 in sample spend and recorded zero bookings. The three room-related terms recorded 11 bookings and stay eligible. Check existing negatives before approval. After applying a supported change to your own account, verify it in Google Ads and compare the same ad group over comparable periods after conversions have had time to arrive. [Full walkthrough for Claude and Claude Code](https://qonvert.ai/blog/google-ads-mcp-for-claude?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_search_terms_demo).

## Review your own campaign

[Start Google Ads setup](https://qonvert.ai/en/sign-in?redirect=%2Fdashboard%2Fonboarding%3Fstart_ads%3Dgoogle_ads&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=google-ads-mcp-for-claude) in Qonvert. If asked to choose an account, select the one that contains the campaign you want to review. Add Qonvert Connect to Claude, authorize the project, and install the [Free Google Ads Agent Skill](../skills/google-ads-mcp/SKILL.md). See the [connection guide](connect-qonvert.md).

### Connect in Claude Code

From the directory where you want to use Qonvert, run:

```bash
claude mcp add --transport http qonvert https://mcp.qonvert.ai/mcp
```

In Claude Code, run `/mcp`, select `qonvert`, and complete OAuth. Select the Qonvert project for the campaign’s website and authorize the intended Google Ads account. If the connector is already configured, use `/mcp` to check its status and reconnect if prompted. [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

### Run the first read-only check

> Check which Qonvert project and Google Ads account are connected. In that account, review my existing Search campaign **[campaign name or ID]** over the last seven complete days. Show spend, recorded conversions, and the search terms you can actually read. Propose at most one supported change for my review and show the evidence. Keep relevant buyer queries eligible and leave the campaign as it is.

If Claude exposes the connected tools by name, use `google_ads_mcp` to check the connection and `inspect_ads_optimization` for the selected campaign. If the campaign is missing or the report needs additional access, use the returned setup link or try the synthetic CSV above. [Google Ads MCP reference](https://qonvert.ai/mcp?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_first_audit_reference#google-ads)

## Continue after the trial

[Choose a paid Qonvert plan](https://qonvert.ai/sign-in?redirect=%2Fdashboard%2Fsettings%3Futm_source%3Dgithub%26utm_medium%3Dguide%26utm_campaign%3Dqonvert_marketing_skills_upgrade%26utm_content%3Dgoogle-ads-mcp-for-claude%23billing-plans&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills_upgrade&utm_content=google-ads-mcp-for-claude) for ongoing access to the features included in that plan.

## Guía rápida en español

Revisa una campaña de Google Ads que ya está en marcha. Compara el gasto, las conversiones registradas y los términos de búsqueda disponibles. Pide una sola propuesta con datos para poder revisarla.

[Empieza tu prueba de 3 días](https://qonvert.ai/es/services/google-ads?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_es_google_ads_trial). Las cuentas elegibles pueden empezar sin tarjeta. En la página de Google Ads, elige **Continuar con Google** o [entra directamente a la configuración de Google Ads](https://qonvert.ai/es/sign-in?redirect=%2Fdashboard%2Fonboarding%3Fstart_ads%3Dgoogle_ads&utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_es_google_ads_setup). Conecta la cuenta publicitaria de la campaña, agrega Qonvert Connect en [los conectores de Claude](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) con `https://mcp.qonvert.ai/mcp` y autoriza el proyecto y la cuenta correspondientes.

> Confirma el proyecto de Qonvert y la cuenta de Google Ads. Revisa mi campaña de Búsqueda [nombre o ID] durante los últimos siete días completos. Muestra el gasto, las conversiones registradas y los términos de búsqueda disponibles. Si los datos lo justifican, propón un solo cambio para revisar. Mantén la campaña tal como está.

Para probar sin conectar una cuenta, adjunta el [CSV del hotel ficticio](https://raw.githubusercontent.com/Qonvert-Marketing-AI/qonvert-marketing-skills/5555d1062c5ef0e1f1c3d99adfe38dba4faeeed4/guides/examples/google-ads-search-terms-demo.csv) y pide un término para excluir. En esos datos, `hotel front desk jobs` consumió USD 84 y registró cero reservas. Revisa la propuesta de añadir `[hotel front desk jobs]` como palabra clave negativa exacta en el grupo City Rooms.

[Referencia de Google Ads MCP](https://qonvert.ai/es/mcp?utm_source=github&utm_medium=guide&utm_campaign=qonvert_marketing_skills&utm_content=claude_es_google_ads_docs#google-ads). La consulta de campañas reales requiere acceso a la cuenta elegida. Cualquier cambio requiere aprobación.
