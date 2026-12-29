# Developer Reference Data: CVE, Certificates, Countries & Packages (20 Tools) install guide for AI agents

- Server: Developer Reference Data: CVE, Certificates, Countries & Packages (20 Tools) (`developer-reference-data`)
- MCP endpoint: https://developer-reference-data.mcpize.run/mcp (Streamable HTTP)
- Auth header: Authorization: Bearer YOUR_MCPIZE_API_KEY
- Get a key or pay per call with x402 ($0.01 USDC on Base): https://mcpize.com/mcp/developer-reference-data
- Plans: Free $0 (50 calls/month); Pro $9/month (3,673 calls/month); Business $29/month (11,836 calls/month)
- Tools (20): get_cat_facts, get_cve_record, get_latest_cve_records, get_uk_carbon_factors, list_canada_cities, list_cat_breeds, list_cisa_kev_vulnerabilities, list_cocoapods_pods, list_country_cities, list_country_currencies, list_country_dial_codes, list_country_flags, list_country_population, list_us_states, lookup_file_hash, search_cdnjs_libraries, search_certspotter_certificates, search_clickup_templates, search_clinical_trials, search_codeberg_repos

## Client setup

Claude Code:

```bash
claude mcp add --transport http developer-reference-data https://developer-reference-data.mcpize.run/mcp --header "Authorization: Bearer YOUR_MCPIZE_API_KEY"
```

Cursor: copy configs/cursor.mcp.json to ~/.cursor/mcp.json or .cursor/mcp.json.

VS Code: copy configs/vscode.mcp.json to .vscode/mcp.json.

ChatGPT: add the MCP server URL in Settings -> Connectors -> Developer mode, or use configs/chatgpt-responses-api.json with the OpenAI Responses API.

## First call

Ask: "Give me a random cat fact"

Full tool schemas: tools.json. Sample real output: examples/sample-output.json. Glama connector: https://glama.ai/mcp/connectors/io.github.benthepythondev00/developer-reference-data.
