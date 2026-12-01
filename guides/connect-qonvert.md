# Connect Qonvert MCP

A Qonvert account and a connected project source are required to use the skills in this repository. [Register or sign in](https://qonvert.ai/sign-in)

1. Open a Qonvert project and connect the account, property or counter you want to use.
2. Add `https://mcp.qonvert.ai/mcp` as a Streamable HTTP MCP server in your assistant. Reuse an existing connection if you already added Qonvert.
3. Sign in through the client's OAuth flow. Choose the project and authorize the necessary source access. Complete any sign-in step in the browser and keep credentials out of the conversation.
4. Install one of the skill folders from the [catalog](../README.md#skills). The assistant can use MCP discovery (`tools/list`) to see available tools. If a call requires more access, follow the returned authorization or setup step for the selected source and then resume the request.
