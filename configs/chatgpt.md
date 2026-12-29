# ChatGPT setup for Developer Reference Data: CVE, Certificates, Countries & Packages (20 Tools)

Open Settings -> Connectors -> Advanced -> Developer mode -> Create connector.

- Name: `developer-reference-data`
- MCP server URL: `https://developer-reference-data.mcpize.run/mcp`
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY` when custom headers are available
- Key: https://mcpize.com/mcp/developer-reference-data

For the OpenAI Responses API, copy `configs/chatgpt-responses-api.json` into the request `tools` array and replace `YOUR_MCPIZE_API_KEY`. Keyless x402 pay-per-call is $0.01 USDC on Base per call.
